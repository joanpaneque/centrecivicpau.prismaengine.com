<script setup lang="ts">
import { ArrowLeft, Banknote, CheckCircle2, ClipboardSignature, CreditCard, FileText, Minus, Plus, Printer, Split, Trash2, UserRound, Wallet } from '@lucide/vue';
import { computed, reactive, ref, watch } from 'vue';
import { toast } from 'vue-sonner';
import CustomerPicker from '@/components/pos/CustomerPicker.vue';
import LinePriceDialog from '@/components/pos/LinePriceDialog.vue';
import MoneyKeypad from '@/components/pos/MoneyKeypad.vue';
import PrintPreview from '@/components/pos/PrintPreview.vue';
import { Button } from '@/components/ui/button';
import { Checkbox } from '@/components/ui/checkbox';
import { Dialog, DialogContent, DialogFooter, DialogHeader, DialogTitle } from '@/components/ui/dialog';
import { Input } from '@/components/ui/input';
import { t, tr } from '@/i18n';
import { issueDeliveryNote, issueTicket, orderLabel, pendingSelection, printOrOpen, selectionTotal, splits, surchargeRateFor, waiterName } from '@/pos/cashier';
import type { PaymentInput, Selection } from '@/pos/cashier';
import { uuid } from '@/pos/crypto';
import { assignCustomer } from '@/pos/customers';
import { formatMoney, parseMoney } from '@/pos/money';
import { childLines, editSentLines, markProforma, proformaDocument, proformaTitle, unpricedGroups } from '@/pos/orders';
import type { LineEdit, LineGroup } from '@/pos/orders';
import { directTicketPrinter, lineAmount } from '@/pos/print';
import { go, route } from '@/pos/router';
import { followOrder, isActive, state } from '@/pos/store';
import { enqueue } from '@/pos/sync';
import type { OrderLine, PrintDocument } from '@/pos/types';

type Mode = 'all' | 'items' | 'equal';
/** note: a delivery note (albarà) instead of a payment; only for an order with a customer. */
type Method = 'cash' | 'card' | 'mixed' | 'note';

const MODES: Mode[] = ['all', 'items', 'equal'];
const PAYMENT_METHODS: { id: Method; icon: typeof Banknote }[] = [
    { id: 'cash', icon: Banknote },
    { id: 'card', icon: CreditCard },
    { id: 'mixed', icon: Split },
];

const order = computed(() => {
    const found = followOrder(route.value.params[0]);

    return found && isActive(found) ? found : null;
});

const mode = ref<Mode>('all');
const method = ref<Method>('cash');
const canNote = computed(() => !!order.value?.customer && !order.value.collectsNotes);
const METHODS = computed(() => (canNote.value ? [...PAYMENT_METHODS, { id: 'note' as Method, icon: ClipboardSignature }] : PAYMENT_METHODS));
const isNote = computed(() => method.value === 'note' && canNote.value);
const tendered = ref('');
const cardAmount = ref('');
const customCents = ref<number | null>(null);
const keypadOpen = ref(false);
const keypadValue = ref('');
const chosen = reactive<Record<string, number>>({});
const charging = ref(false);
const printing = ref(false);
const printingProforma = ref(false);
/** Tickets only print when asked: unticked on every charge. */
const printOnCharge = ref(false);
/** The ticket printer prints by itself: tickets come out on charging, no PDF. */
const directPrinter = computed(() => directTicketPrinter());
const pickingCustomer = ref(false);
const result = ref<{ fullNumber: string; document: PrintDocument; change: number; tip: number; surplus: number; closed: boolean; printed: boolean } | null>(null);

const pending = computed(() => (order.value ? pendingSelection(order.value) : []));
/** Lines taken without price: the cashier must price them before charging. */
const missingPrices = computed(() => (order.value ? unpricedGroups(order.value) : []));
let priceSaved = false;

async function saveMissingPrice(group: LineGroup, edit: LineEdit): Promise<void> {
    priceSaved = true;
    await editSentLines(group.lines.filter((l) => !l.voided), edit);
}

function closeMissingPrice(): void {
    if (!priceSaved && order.value) {
        go(order.value.tableId ? `/taula/${order.value.tableId}` : `/comanda/${order.value.uuid}`);
    }

    priceSaved = false;
}
const split = computed(() => (order.value ? (splits[order.value.uuid] ?? null) : null));
const parts = ref(split.value?.parts ?? 2);
const paidParts = computed(() => split.value?.paidParts ?? 0);
const partsLeft = computed(() => Math.max(1, parts.value - paidParts.value));
const surchargeRate = computed(() => surchargeRateFor(order.value));

watch(
    () => split.value,
    (value) => {
        if (value) {
            mode.value = 'equal';
            parts.value = value.parts;
        }
    },
    { immediate: true },
);

// A delivery note takes the whole bill.
watch(isNote, (value) => {
    if (value && mode.value !== 'all') {
        setMode('all');
    }
});

watch(canNote, (value) => {
    if (!value && method.value === 'note') {
        method.value = 'cash';
    }
});

watch(method, (value) => {
    if (customCents.value !== null && (value === 'cash' || value === 'mixed')) {
        tendered.value = formatMoney(customCents.value, false);
    }
});

const selection = computed<Selection>(() => {
    if (mode.value === 'items') {
        return pending.value.filter(({ line }) => (chosen[line.uuid] ?? 0) > 0).map(({ line }) => ({ line, quantity: chosen[line.uuid] }));
    }

    return pending.value;
});

const full = computed(() => (order.value ? selectionTotal(order.value, pending.value).total : 0));
const remainingBill = computed(() => Math.max(0, full.value - (split.value?.paidAmount ?? 0)));
const equalShare = computed(() => {
    if (mode.value !== 'equal') {
        return 0;
    }

    return partsLeft.value === 1 ? remainingBill.value : Math.round(remainingBill.value / partsLeft.value);
});
const factor = computed(() => {
    if (mode.value !== 'equal') {
        return 1;
    }

    if (!full.value) {
        return 0;
    }

    const consumption = customCents.value !== null ? Math.min(customCents.value, remainingBill.value) : equalShare.value;

    return consumption / full.value;
});
const due = computed(() => (order.value && selection.value.length ? selectionTotal(order.value, selection.value, factor.value).total : 0));
const baseDue = computed(() => (mode.value === 'equal' ? equalShare.value : due.value));
const remainingAfter = computed(() => {
    if (mode.value === 'equal') {
        return Math.max(0, remainingBill.value - due.value);
    }

    return Math.max(0, full.value - due.value);
});

const cardCents = computed(() => (method.value === 'mixed' ? Math.min(due.value, parseMoney(cardAmount.value)) : method.value === 'card' ? due.value : 0));
const cashCents = computed(() => (isNote.value ? 0 : due.value - cardCents.value));
const tenderedCents = computed(() => (tendered.value ? parseMoney(tendered.value) : cashCents.value));
const change = computed(() => Math.max(0, tenderedCents.value - cashCents.value));
const insufficient = computed(() => cashCents.value > 0 && tenderedCents.value < cashCents.value);
const tipCents = computed(() => {
    if (method.value !== 'card' || customCents.value === null) {
        return 0;
    }

    return Math.max(0, customCents.value - due.value);
});
const surplus = computed(() => (tipCents.value > 0 ? tipCents.value : change.value));
const quickAmounts = computed(() => {
    const amounts = new Set<number>();

    for (const note of [500, 1000, 2000, 5000, 10000]) {
        if (note >= cashCents.value) {
            amounts.add(note);
        }
    }

    amounts.add(Math.ceil(cashCents.value / 100) * 100);

    return [...amounts].filter((a) => a > cashCents.value).sort((a, b) => a - b).slice(0, 4);
});

/** Paying by products: what this person is about to pay, as a ticket floating next to the list. */
const previewLines = computed(() =>
    mode.value === 'items' ? selection.value.map(({ line, quantity }) => ({ uuid: line.uuid, name: lineName(line.uuid), quantity, amount: unitAmount(line.uuid) * quantity })) : [],
);

function lineName(uuid: string): string {
    const line = order.value?.lines.find((l) => l.uuid === uuid);

    return line ? tr(line.name) : '';
}

function lineDetails(uuid: string): string[] {
    const line = order.value?.lines.find((l) => l.uuid === uuid);

    if (!order.value || !line) {
        return [];
    }

    return [...line.modifiers.map((m) => `+ ${tr(m.name)}`), ...childLines(order.value, line).filter((c) => !c.voided).map((c) => `· ${tr(c.name)}`)];
}

function unitAmount(uuid: string): number {
    const line = order.value?.lines.find((l) => l.uuid === uuid);

    return order.value && line ? lineAmount(line, order.value.lines, 1) : 0;
}

/** Until the ticket is issued the cashier can still correct quantities (or drop a line). */
const canEditQuantities = computed(() => !split.value && !charging.value);

function quantityEditable(line: OrderLine): boolean {
    return canEditQuantities.value && !!order.value && !childLines(order.value, line).length;
}

async function changeQuantity(line: OrderLine, delta: number): Promise<void> {
    if (!quantityEditable(line)) {
        return;
    }

    const target = line.quantity + delta;
    customCents.value = null;

    if (target - line.paidQuantity <= 0) {
        await enqueue('line.void', { lineUuid: line.uuid, quantity: line.quantity - line.paidQuantity, reason: null, splitUuid: uuid() });

        return;
    }

    await enqueue('line.quantity', { lineUuid: line.uuid, quantity: target });
}

function adjust(uuid: string, available: number, delta: number): void {
    chosen[uuid] = Math.min(available, Math.max(0, (chosen[uuid] ?? 0) + delta));
    customCents.value = null;
}

function toggleLine(uuid: string, available: number): void {
    chosen[uuid] = (chosen[uuid] ?? 0) === available ? 0 : available;
    customCents.value = null;
}

function setMode(value: Mode): void {
    if (split.value && value !== 'equal') {
        toast.error(t('cashier.splitInProgress'));

        return;
    }

    mode.value = value;
    customCents.value = null;
}

function setParts(delta: number): void {
    if (split.value) {
        return;
    }

    parts.value = Math.min(20, Math.max(2, parts.value + delta));
    customCents.value = null;
}

function openPaidMore(): void {
    keypadValue.value = customCents.value ? formatMoney(customCents.value, false) : '';
    keypadOpen.value = true;
}

function confirmPaidMore(cents: number): void {
    customCents.value = cents;
    keypadOpen.value = false;

    if (method.value === 'cash' || method.value === 'mixed') {
        tendered.value = formatMoney(cents, false);
    }
}

function clearPaidMore(): void {
    customCents.value = null;
}

async function charge(): Promise<void> {
    if (!order.value || due.value <= 0 || insufficient.value || charging.value || missingPrices.value.length) {
        return;
    }

    if (!state.cashier?.session) {
        toast.error(t('cashier.sessionClosed'));

        return;
    }

    const payments: PaymentInput[] = [];
    const cardPay = cardCents.value + tipCents.value;
    const cashTendered = customCents.value !== null && (method.value === 'cash' || method.value === 'mixed')
        ? Math.max(tenderedCents.value, customCents.value)
        : tenderedCents.value;

    if (cardPay > 0) {
        payments.push({ method: 'card', amount: cardPay });
    }

    if (cashCents.value > 0) {
        payments.push({ method: 'cash', amount: cashCents.value, tendered: cashTendered });
    }

    charging.value = true;

    try {
        const current = order.value;
        const isEqual = mode.value === 'equal';
        const coversRest = isEqual && remainingAfter.value <= 0;
        const finalPart = isEqual && (partsLeft.value === 1 || coversRest);
        const issued = await issueTicket(current, selection.value, payments, {
            factor: factor.value,
            partLabel: isEqual ? t('cashier.partOf', { n: paidParts.value + 1, total: parts.value }) : null,
            markPaid: !isEqual || finalPart,
            closeOrder: mode.value === 'all' || finalPart,
            tip: tipCents.value,
            print: printOnCharge.value,
        });

        if (isEqual) {
            if (finalPart) {
                delete splits[current.uuid];
            } else {
                splits[current.uuid] = { parts: parts.value, paidParts: paidParts.value + 1, paidAmount: (split.value?.paidAmount ?? 0) + due.value };
            }
        }

        for (const key of Object.keys(chosen)) {
            delete chosen[key];
        }

        tendered.value = '';
        cardAmount.value = '';
        customCents.value = null;
        printOnCharge.value = false;
        result.value = { ...issued, surplus: issued.change + issued.tip, closed: !isActive(followOrder(current.uuid)) };
        toast.success(t('cashier.ticketIssued', { number: issued.fullNumber }));
    } catch (error) {
        toast.error(error instanceof Error && error.message === 'cashier_not_ready' ? t('cashier.notCashierDevice') : t('common.error'));
    } finally {
        charging.value = false;
    }
}

async function issueNote(): Promise<void> {
    if (!order.value || !isNote.value || due.value <= 0 || charging.value || missingPrices.value.length) {
        return;
    }

    charging.value = true;

    try {
        const outcome = await issueDeliveryNote(order.value, pending.value);
        toast.success(outcome === 'printed' ? t('deliveryNotes.printed', { name: directPrinter.value?.name ?? '' }) : t('deliveryNotes.done'));
        go('/sala');
    } catch {
        toast.error(t('common.error'));
    } finally {
        charging.value = false;
    }
}

async function printProforma(): Promise<void> {
    if (!order.value || printingProforma.value) {
        return;
    }

    printingProforma.value = true;

    try {
        const outcome = await printOrOpen('bill', proformaTitle(order.value), proformaDocument(order.value, pending.value));
        await markProforma(order.value);

        if (outcome === 'printed') {
            toast.success(t('cashier.sentTo', { name: directPrinter.value?.name ?? '' }));
        }

        go('/sala');
    } catch {
        toast.error(t('common.error'));
    } finally {
        printingProforma.value = false;
    }
}

/** The mock ticket of this person's part on paper (a proforma), to show them before charging. */
const printingPreview = ref(false);

async function printPreview(): Promise<void> {
    if (!order.value || !selection.value.length || printingPreview.value) {
        return;
    }

    printingPreview.value = true;

    try {
        if ((await printOrOpen('bill', proformaTitle(order.value), proformaDocument(order.value, selection.value))) === 'printed') {
            toast.success(t('cashier.sentTo', { name: directPrinter.value?.name ?? '' }));
        }
    } catch {
        toast.error(t('common.error'));
    } finally {
        printingPreview.value = false;
    }
}

async function printTicket(): Promise<void> {
    if (!result.value || printing.value) {
        return;
    }

    printing.value = true;

    try {
        const first = !result.value.printed;
        const title = first ? `${t('cashier.title')} · ${result.value.fullNumber}` : `${t('cashier.reprint')} · ${result.value.fullNumber}`;

        if ((await printOrOpen(first ? 'ticket' : 'reprint', title, result.value.document)) === 'printed') {
            result.value.printed = true;
            toast.success(t('cashier.sentTo', { name: directPrinter.value?.name ?? '' }));
        }
    } catch {
        toast.error(t('common.error'));
    } finally {
        printing.value = false;
    }
}

function finish(): void {
    const closed = result.value?.closed;
    result.value = null;

    if (closed || !order.value) {
        go('/sala');
    }
}
</script>

<template>
    <div v-if="!order && !result" class="flex h-full flex-col items-center justify-center gap-4 p-6 text-center">
        <p class="text-slate-500">{{ t('cashier.orderClosed') }}</p>
        <Button class="bg-[#00056a]" @click="go('/caixa')"><ArrowLeft class="size-4" /> {{ t('cashier.title') }}</Button>
    </div>

    <div v-else-if="order" class="grid h-full min-h-0 lg:grid-cols-[1fr_420px]">
        <section class="flex min-h-0 flex-col border-r bg-white dark:bg-slate-900">
            <header class="flex items-center gap-2 border-b p-3">
                <Button variant="ghost" size="icon" class="size-11" @click="go('/caixa')"><ArrowLeft class="size-5" /></Button>
                <div class="min-w-0 flex-1">
                    <h2 class="truncate text-lg font-bold">{{ orderLabel(order) }}</h2>
                    <p class="text-xs text-slate-500">{{ waiterName(order) }}<template v-if="order.guests"> · {{ t('floor.guests', { count: order.guests }) }}</template></p>
                </div>
                <Button variant="outline" class="h-11 gap-1 px-3" :title="t('customers.button')" @click="pickingCustomer = true">
                    <UserRound class="size-4" />
                    <span v-if="order.customer" class="font-bold">{{ order.customer.code }}</span>
                    <span v-else class="max-sm:hidden">{{ t('customers.button') }}</span>
                </Button>
                <Button variant="outline" class="h-11" @click="go(order.tableId ? `/taula/${order.tableId}` : `/comanda/${order.uuid}`)">{{ t('order.title') }}</Button>
            </header>
            <CustomerPicker v-if="pickingCustomer" :current="order.customer ?? null" @select="(customer) => order && assignCustomer(order, customer)" @close="pickingCustomer = false" />

            <div class="flex gap-1 border-b p-2">
                <button
                    v-for="m in MODES"
                    :key="m"
                    type="button"
                    class="h-11 flex-1 rounded-lg text-sm font-medium disabled:opacity-40"
                    :class="mode === m ? 'bg-[#00056a] text-white' : 'bg-slate-100 dark:bg-slate-800'"
                    :disabled="isNote && m !== 'all'"
                    @click="setMode(m)"
                >
                    {{ m === 'all' ? t('cashier.payAll') : m === 'items' ? t('cashier.splitByItems') : t('cashier.splitEqual') }}
                </button>
            </div>

            <div v-if="mode === 'equal'" class="flex items-center justify-between gap-3 border-b bg-slate-50 p-3 dark:bg-slate-800">
                <span class="font-medium">{{ t('cashier.parts') }}</span>
                <div class="flex items-center gap-2">
                    <Button variant="outline" size="icon" class="size-10" :disabled="!!split" @click="setParts(-1)"><Minus class="size-4" /></Button>
                    <span class="w-8 text-center text-xl font-bold">{{ parts }}</span>
                    <Button variant="outline" size="icon" class="size-10" :disabled="!!split" @click="setParts(1)"><Plus class="size-4" /></Button>
                </div>
                <span class="text-sm font-semibold">{{ t('cashier.partOf', { n: paidParts + 1, total: parts }) }}</span>
            </div>

            <p v-if="mode === 'items'" class="px-4 pt-3 text-sm text-slate-500">{{ t('cashier.selectItems') }}</p>

            <div class="relative min-h-0 flex-1">
                <ul class="h-full divide-y overflow-y-auto" :class="mode === 'items' ? 'pb-72' : ''">
                    <li v-for="{ line, quantity } in pending" :key="line.uuid" class="flex items-center gap-3 px-4 py-3">
                        <template v-if="mode === 'items'">
                            <div class="flex items-center gap-1">
                                <Button variant="outline" size="icon" class="size-10" @click="adjust(line.uuid, quantity, -1)"><Minus class="size-4" /></Button>
                                <span class="w-12 text-center text-lg font-bold tabular-nums">{{ chosen[line.uuid] ?? 0 }}/{{ quantity }}</span>
                                <Button variant="outline" size="icon" class="size-10" @click="adjust(line.uuid, quantity, 1)"><Plus class="size-4" /></Button>
                            </div>
                        </template>
                        <div v-else-if="quantityEditable(line)" class="flex items-center gap-1">
                            <Button variant="outline" size="icon" class="size-10" :aria-label="t('cashier.lessQuantity')" @click="changeQuantity(line, -1)">
                                <Trash2 v-if="quantity === 1" class="size-4 text-red-600" />
                                <Minus v-else class="size-4" />
                            </Button>
                            <span class="w-8 text-center text-lg font-bold tabular-nums">{{ quantity }}</span>
                            <Button variant="outline" size="icon" class="size-10" :aria-label="t('cashier.moreQuantity')" @click="changeQuantity(line, 1)"><Plus class="size-4" /></Button>
                        </div>
                        <span v-else class="w-8 text-center text-lg font-bold tabular-nums">{{ quantity }}</span>
                        <button type="button" class="min-w-0 flex-1 text-left" @click="mode === 'items' && toggleLine(line.uuid, quantity)">
                            <span class="block truncate font-medium">{{ lineName(line.uuid) }}</span>
                            <span v-for="detail in lineDetails(line.uuid)" :key="detail" class="block truncate text-xs text-slate-500">{{ detail }}</span>
                        </button>
                        <span class="font-semibold tabular-nums">{{ formatMoney(mode === 'items' ? unitAmount(line.uuid) * (chosen[line.uuid] ?? 0) : unitAmount(line.uuid) * quantity) }}</span>
                    </li>
                </ul>

                <!-- Paying by products: a mock ticket of this person's part, floating at the right edge of the list -->
                <aside
                    v-if="mode === 'items'"
                    class="pointer-events-none absolute right-3 bottom-3 flex max-h-[calc(100%-1.5rem)] w-64 flex-col rounded-sm bg-white font-mono text-xs text-slate-900 shadow-xl ring-1 ring-slate-200 sm:w-72 dark:bg-slate-100"
                    aria-live="polite"
                >
                    <div class="relative border-b border-dashed border-slate-300 px-10 py-2 text-center">
                        <p class="font-bold tracking-wide uppercase">{{ t('cashier.previewTitle') }}</p>
                        <p class="truncate text-[11px] text-slate-500">{{ orderLabel(order) }}</p>
                        <button
                            type="button"
                            class="pointer-events-auto absolute top-1/2 right-1.5 flex size-8 -translate-y-1/2 items-center justify-center rounded-md text-slate-600 hover:bg-slate-100 disabled:opacity-40"
                            :disabled="!previewLines.length || printingPreview"
                            :title="t('cashier.previewPrint')"
                            :aria-label="t('cashier.previewPrint')"
                            @click="printPreview"
                        >
                            <Printer class="size-4" />
                        </button>
                    </div>
                    <div class="min-h-0 flex-1 overflow-y-auto px-3 py-2">
                        <p v-if="!previewLines.length" class="py-3 text-center text-slate-500">{{ t('cashier.previewEmpty') }}</p>
                        <div v-for="row in previewLines" :key="row.uuid" class="flex gap-2 py-0.5">
                            <span class="shrink-0 tabular-nums">{{ row.quantity }}</span>
                            <span class="min-w-0 flex-1 truncate">{{ row.name }}</span>
                            <span class="shrink-0 tabular-nums">{{ formatMoney(row.amount, false) }}</span>
                        </div>
                    </div>
                    <div class="border-t border-dashed border-slate-300 px-3 py-2">
                        <p v-if="surchargeRate && previewLines.length" class="flex justify-between text-[11px] text-slate-500">
                            <span>{{ t('cashier.surcharge', { percent: surchargeRate }) }}</span>
                            <span>{{ t('cashier.included') }}</span>
                        </p>
                        <p class="flex justify-between text-sm font-bold">
                            <span>{{ t('common.total').toUpperCase() }}</span>
                            <span class="tabular-nums">{{ formatMoney(due) }}</span>
                        </p>
                    </div>
                </aside>
            </div>

            <footer class="space-y-1 border-t p-4 text-sm">
                <div v-if="surchargeRate" class="flex justify-between text-slate-500">
                    <span>{{ t('cashier.surcharge', { percent: surchargeRate }) }}</span>
                    <span>{{ t('cashier.included') }}</span>
                </div>
                <div class="flex justify-between text-base font-semibold">
                    <span>{{ t('common.total') }}</span>
                    <span class="tabular-nums">{{ formatMoney(full) }}</span>
                </div>
                <div v-if="split" class="flex justify-between text-emerald-700">
                    <span>{{ t('cashier.alreadyPaid') }}</span>
                    <span class="tabular-nums">{{ formatMoney(split.paidAmount) }}</span>
                </div>
            </footer>
        </section>

        <section class="flex min-h-0 flex-col gap-4 overflow-y-auto bg-slate-50 p-4 dark:bg-slate-950">
            <div class="rounded-2xl bg-[#00056a] p-5 text-white">
                <p class="text-sm opacity-80">{{ t('cashier.charge') }}</p>
                <p class="text-4xl font-bold tabular-nums">{{ formatMoney(customCents && method === 'card' ? customCents : due) }}</p>
                <p v-if="remainingAfter" class="mt-1 text-sm opacity-80">{{ t('cashier.remaining') }}: {{ formatMoney(remainingAfter) }}</p>
                <p v-if="customCents" class="mt-1 text-sm opacity-80">{{ mode === 'equal' ? t('cashier.partShare') : t('cashier.dueAmount') }}: {{ formatMoney(baseDue) }}</p>
            </div>

            <Button variant="outline" class="h-14 w-full text-base" :disabled="full <= 0 || printingProforma" @click="printProforma">
                <FileText class="size-5" /> {{ printingProforma ? (directPrinter ? t('cashier.sending') : t('cashier.openingPdf')) : t('cashier.printProforma') }}
            </Button>

            <div v-if="due > 0 && !isNote" class="space-y-2">
                <Button variant="outline" class="h-14 w-full text-base" @click="openPaidMore">{{ t('cashier.paidMore') }}</Button>
                <button v-if="customCents" type="button" class="w-full text-sm text-slate-500 underline" @click="clearPaidMore">{{ t('cashier.paidMoreClear') }}</button>
            </div>

            <div class="grid gap-2" :class="METHODS.length > 3 ? 'grid-cols-4' : 'grid-cols-3'">
                <button
                    v-for="m in METHODS"
                    :key="m.id"
                    type="button"
                    class="flex h-16 flex-col items-center justify-center gap-1 rounded-xl border-2 bg-white text-sm font-medium dark:bg-slate-900"
                    :class="method === m.id ? 'border-[#00056a] text-[#00056a] dark:border-blue-400 dark:text-blue-300' : 'border-transparent'"
                    @click="method = m.id"
                >
                    <component :is="m.icon" class="size-6" />
                    {{ t(`cashier.${m.id}`) }}
                </button>
            </div>

            <div v-if="method === 'mixed'" class="space-y-1">
                <label class="text-sm font-medium">{{ t('cashier.cardAmount') }}</label>
                <Input v-model="cardAmount" inputmode="decimal" class="h-12 text-lg" placeholder="0,00" />
                <p class="text-sm text-slate-500">{{ t('cashier.cashAmount') }}: {{ formatMoney(cashCents) }}</p>
            </div>

            <div v-if="cashCents > 0" class="space-y-2">
                <label class="text-sm font-medium">{{ t('cashier.tendered') }}</label>
                <Input v-model="tendered" inputmode="decimal" class="h-12 text-lg" :placeholder="formatMoney(cashCents, false)" @keyup.enter="charge" />
                <div class="grid grid-cols-4 gap-2">
                    <Button variant="outline" class="h-11" @click="tendered = ''">{{ t('cashier.exact') }}</Button>
                    <Button v-for="amount in quickAmounts" :key="amount" variant="outline" class="h-11" @click="tendered = formatMoney(amount, false)">{{ formatMoney(amount) }}</Button>
                </div>
                <div class="flex items-center justify-between rounded-xl bg-white p-3 text-lg dark:bg-slate-900" :class="insufficient ? 'text-red-600' : ''">
                    <span>{{ insufficient ? t('cashier.insufficient') : t('cashier.change') }}</span>
                    <span class="font-bold tabular-nums">{{ formatMoney(change) }}</span>
                </div>
            </div>

            <p v-if="isNote" class="rounded-xl bg-amber-50 px-4 py-3 text-sm text-amber-900">{{ t('deliveryNotes.help', { code: order.customer?.code ?? '' }) }}</p>
            <Button v-if="isNote" class="mt-auto h-16 bg-amber-600 text-xl hover:bg-amber-700" :disabled="due <= 0 || charging" @click="issueNote">
                <ClipboardSignature class="size-6" /> {{ charging ? t('cashier.sending') : t('deliveryNotes.print') }}
            </Button>
            <label v-if="!isNote" class="mt-auto flex h-14 cursor-pointer items-center gap-3 rounded-xl border-2 bg-white px-4 text-base font-medium dark:bg-slate-900" :class="printOnCharge ? 'border-[#00056a]' : 'border-transparent'">
                <Checkbox v-model="printOnCharge" class="size-6" />
                <FileText class="size-5 text-slate-500" />
                <span class="flex-1">{{ t('cashier.printOnCharge') }}</span>
                <span v-if="printOnCharge && directPrinter" class="truncate text-sm font-normal text-slate-500">{{ directPrinter.name }}</span>
            </label>
            <Button v-if="!isNote" class="h-16 bg-emerald-600 text-xl hover:bg-emerald-700" :disabled="due <= 0 || insufficient || charging" @click="charge">
                <Wallet class="size-6" /> {{ charging ? t('cashier.charging') : `${t('cashier.charge')} ${formatMoney(customCents && method === 'card' ? customCents : due)}` }}
            </Button>
            <p v-if="surplus > 0" class="rounded-xl bg-amber-100 px-4 py-3 text-center text-lg font-semibold text-amber-950 dark:bg-amber-900/40 dark:text-amber-100">
                {{ t('cashier.surplus', { amount: formatMoney(surplus) }) }}
            </p>
        </section>

        <Teleport to="body">
            <MoneyKeypad
                v-if="keypadOpen"
                v-model="keypadValue"
                :title="t('cashier.paidMore')"
                :min-cents="baseDue + 1"
                @confirm="confirmPaidMore"
                @cancel="keypadOpen = false"
            />
        </Teleport>

        <LinePriceDialog
            v-if="missingPrices.length && !result"
            :key="missingPrices[0].key"
            :name="missingPrices[0].first.name"
            :unit-price="missingPrices[0].first.unitPrice"
            :unpriced="true"
            :product-id="missingPrices[0].first.productId"
            :title="t('order.missingPrices', { count: missingPrices.length })"
            :description="t('order.missingPricesHelp', { quantity: missingPrices[0].quantity, name: tr(missingPrices[0].first.name) })"
            :confirm-label="t('order.saveAndContinue')"
            @save="(edit) => saveMissingPrice(missingPrices[0], edit)"
            @close="closeMissingPrice"
        />
    </div>

    <Dialog :open="!!result" @update:open="(v) => !v && finish()">
        <DialogContent class="max-h-[92vh] overflow-y-auto sm:max-w-md">
            <DialogHeader>
                <DialogTitle class="flex items-center gap-2"><CheckCircle2 class="size-6 text-emerald-600" /> {{ t('cashier.ticketIssued', { number: result?.fullNumber ?? '' }) }}</DialogTitle>
            </DialogHeader>
            <div v-if="result && result.change > 0" class="rounded-xl bg-amber-100 p-4 text-center text-amber-900">
                <p class="text-sm">{{ t('cashier.change') }}</p>
                <p class="text-4xl font-bold tabular-nums">{{ formatMoney(result.change) }}</p>
            </div>
            <div class="flex justify-center"><PrintPreview v-if="result" :document="result.document" /></div>
            <p v-if="result && result.surplus > 0" class="rounded-xl bg-amber-100 px-4 py-3 text-center text-lg font-semibold text-amber-950">
                {{ t('cashier.surplus', { amount: formatMoney(result.surplus) }) }}
            </p>
            <p v-if="directPrinter && result?.printed" class="text-center text-sm text-slate-600">{{ t('cashier.ticketSentTo', { name: directPrinter.name }) }}</p>
            <p v-else-if="directPrinter" class="text-center text-sm text-slate-600">{{ t('cashier.ticketNotPrinted') }}</p>
            <template v-else>
                <p class="text-center text-sm text-slate-600">{{ t('cashier.printTicketQuestion') }}</p>
                <p class="text-center text-xs text-slate-500">{{ t('cashier.openPdfHint') }}</p>
            </template>
            <DialogFooter>
                <Button variant="outline" class="h-12 w-full sm:w-auto" @click="finish">{{ result?.closed ? t('common.done') : t('cashier.nextPart') }}</Button>
                <Button v-if="directPrinter" :variant="result?.printed ? 'outline' : 'default'" class="h-12 w-full sm:flex-1" :class="result?.printed ? '' : 'bg-[#00056a]'" :disabled="printing" @click="printTicket">
                    <FileText class="size-5" /> {{ printing ? t('cashier.sending') : result?.printed ? t('cashier.printAgain') : t('cashier.printTicket') }}
                </Button>
                <Button v-else class="h-12 w-full bg-[#00056a] sm:flex-1" :disabled="printing" @click="printTicket">
                    <FileText class="size-5" /> {{ printing ? t('cashier.openingPdf') : t('cashier.openPdf') }}
                </Button>
            </DialogFooter>
        </DialogContent>
    </Dialog>
</template>
