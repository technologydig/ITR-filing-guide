# The ITR-2 Values Workbook
### How to calculate every number you'll type, from the documents in your hand

*Companion to the ITR-2 Filing Playbook for AY 2026-27. That guide covers the process (which screen, which button, which trap); this one covers the arithmetic — manually-entered values traced from source document → formula → portal field. Last checked against official guidance on 19 July 2026.*

> **⚠️ All figures in this workbook are ILLUSTRATIVE.** They belong to a fictional salaried employee ("the filer") holding shares of a fictional US-listed company ("Acme Global Inc.") through a monthly ESPP, with two savings accounts and one fixed deposit. The numbers are internally consistent so every checksum works — but substitute your own figures from your own documents at every step. Slab rates and thresholds change yearly; verify the current year's before reuse.

---

## 0 — The three source documents and what each one feeds

Most confusion dissolves once you see that **every portal field maps to exactly one source**:

| Source document | Values it provides | Portal destination |
|---|---|---|
| **Form 16** (Part B + 12BA) | Salary 17(1), perquisites 17(2), standard deduction, TDS | Schedule Salary, Schedule TDS |
| **AIS** (Part B1 + B2) | Salary/TDS cross-check, savings interest per bank, FD interest | Schedule OS 1b(i), 1b(ii) |
| **Broker statements** — annual (Jan–Dec) **plus** the Jan–Mar quarterly | Purchases, holdings, dividends, US tax withheld | Schedule OS 1a(i) + item 10, Schedule FA A3 |
| *(after paying)* **Challan receipt** | BSR code, date, serial no., amount | Taxes Paid → Self Assessment Tax |

**Rule of thumb: if a number isn't derived from one of these documents, you shouldn't be typing it.**

---

## 1 — Salary values (Form 16 → Schedule Salary)

No calculation — pure mapping. But know the map so you can verify pre-fill:

| Form 16 Part B line | Example value | Portal field |
|---|---|---|
| 1(a) Salary u/s 17(1) | 16,50,000 | Schedule Salary → 1a |
| 1(b) Perquisites u/s 17(2) | 50,000 | Schedule Salary → 1b (with a nature/description — see Playbook Part 6) |
| 1(d) Gross total | 17,00,000 | Auto-computed; must match |
| 4(a) Standard deduction | 75,000 | Auto under 5a |
| Item 6 — Income under "Salaries" | 16,25,000 | The head total — memorize this; it recurs in every summary screen |
| Part A total TDS | 1,30,000 | Schedule TDS 1 |

**Check:** 17(1) + 17(2) − standard deduction = head income. 16,50,000 + 50,000 − 75,000 = **16,25,000** ✓

> The 12BA annexure breaks the perquisite into components (e.g., ESPP discount perquisite 8,000 + other benefits 42,000). You don't need the split in the return — only the total — but the ESPP perquisite line is your **proof of foreign shareholding** and the reason Schedule FA applies to you.

---

## 2 — Interest income (AIS → Schedule OS 1b)

AIS Part B2 lists interest **per bank, per account type**. Your job is a two-bucket sum:

**Bucket 1 — Savings (all banks added together) → field 1b(i):**
```
Bank A savings interest      2,500
Bank B savings interest        500
────────────────────────────────────
Savings total → 1b(i)        3,000
```

**Bucket 2 — Term/fixed deposits (all banks) → field 1b(ii):**
```
Bank A FD interest          15,000   → 1b(ii)
```

Notes:
- AIS may name an FD reporter oddly (e.g., a bank's central processing cell rather than the branch). Match by **account number** to confirm it's yours.
- Interest is reported and taxed on **accrual** — you owe tax on FD interest credited during the FY even if the FD hasn't matured.
- New regime: **no 80TTA** — the full savings interest is taxable. Don't go hunting for the deduction.

---

## 3 — Foreign dividends: deriving the Schedule OS 1a(i) figure

This is the value nobody's documents hand you directly. Four steps.

### Step 3.1 — List every dividend PAID between Apr 1 and Mar 31
Use the **payment date** (not record date, not ex-date). Scan **two** statements — the annual one misses the Feb/Mar payment:

| Payment date | Found in | Gross (USD) | US tax (~25%) | Net (USD) | Net (INR, per statement) |
|---|---|---|---|---|---|
| 10 Jun | Annual stmt (shown as reinvested "Dividend Shares") | 1.00 | 0.25 | 0.75 | — (reinvested) |
| 10 Sep | Annual stmt, Transactions | 1.50 | 0.40 | 1.10 | 94.60 |
| 10 Dec | Annual stmt, Transactions | 2.00 | 0.50 | 1.50 | 130.50 |
| 10 Mar | **Q1 statement**, Dividend Reinvestments | 2.50 | 0.65 | 1.85 | — (reinvested) |

Two things people miss:
- **Reinvested dividends count.** If the statement shows "Dividend Shares" or "Dividend Reinvestment," you received a dividend and bought shares with it. Taxable on receipt.
- **You report GROSS** (before the US withholding), not the net that hit your account.

### Step 3.2 — Convert each gross to INR
The statement usually shows the **net** in INR. Back out the exchange rate, apply it to the gross:

```
implied rate = Net INR ÷ Net USD
Gross INR    = Gross USD × implied rate
```

Worked (example figures):
```
Sep:  94.60 ÷ 1.10 = 86.0 ₹/$   →  1.50 × 86 = 129  ≈ ₹130
Dec: 130.50 ÷ 1.50 = 87.0 ₹/$   →  2.00 × 87 = 174  ≈ ₹175
Jun:  (reinvested, no INR shown; reference rate 85)  →  1.00 × 85 = ₹85
Mar:  (reference rate 88)        →  2.50 × 88 = ₹220
```

> **Rule 115 method:** use the SBI telegraphic-transfer buying rate on the last day of the month immediately preceding the month in which the dividend is declared, distributed, or paid (for example, 31 May for a June dividend). Preserve the rate source and calculation. A broker's converted net amount can be a useful cross-check, but it is not a substitute for the prescribed rate.

### Step 3.3 — Sum → Schedule OS field 1a(i)
```
85 + 130 + 175 + 220 = ₹610  →  enter 610
```

### Step 3.4 — Spread across quarters → Schedule OS item 10, row "Dividend Income referred in Sl.no. 1a(i)"
Assign each dividend to the period containing its **payment date**:

| Period column | Payment dates falling in it | Amount |
|---|---|---|
| Upto 15/6 | 10 Jun | 85 |
| 16/6 – 15/9 | 10 Sep | 130 |
| 16/9 – 15/12 | 10 Dec | 175 |
| 16/12 – 15/3 | 10 Mar | 220 |
| 16/3 – 31/3 | — | 0 |

**The rounding rule:** the five cells must total exactly the 1a(i) figure (the validator checks). If you entered a rounded-up 1a(i) — say ₹620 instead of 610 — bump the **last non-zero cell** by the difference (220 → 230). Which cell absorbs it doesn't matter materially; the last one is conventional.

*Why item 10 matters:* advance tax on dividends is due only after the quarter of receipt. The breakup proves the income arrived through the year — without it the system may assume everything arrived in Q1 and levy notional 234C interest.

---

## 4 — Schedule FA Table A3: deriving all six money values

**Period switch!** Everything here is **calendar year** (Jan 1 – Dec 31), not the financial year. Use the annual broker statement only; the Jan–Mar purchases and Feb/Mar dividend belong to *next year's* FA.

### 4.1 Date of acquiring the interest
First purchase date shown in the annual statement's Purchases section.
> Example: first lot allotted **15 Jan** of the calendar year → enter `15/01/YYYY`. (If you held shares from earlier years, use your original first acquisition date.)

### 4.2 Initial value of the investment (= your total cost, INR)
Sum the **Contribution Amount** column across all purchases in the calendar year, then convert:

```
12 monthly contributions of ~$25 each  ≈  $300 total
$300 × 85 (average rate for the year)   =  ₹25,500
```

Equivalent method: Σ (Purchased Shares × Purchase Price) per lot. Both give your out-of-pocket cost.
> Note the deliberate distinction: for **Schedule FA**, "initial value" = what you *paid* (the discounted price). For **future capital gains**, your cost basis = **FMV on purchase date** (because the discount was already taxed as a perquisite). Two different numbers, two different purposes — keep both statements forever.

### 4.3 Peak value during the period (INR)
Highest value your holding touched during Jan–Dec. Practical computation:
```
for each month-end: cumulative shares held × share price × ₹/$ rate → take the maximum
```
If you only bought throughout the year, the closing value may still be lower than an earlier peak because the share price or exchange rate can fall. Calculate enough dated holding values to identify the actual peak; use peak = closing only when your records support that result.
> Example: after checking the dated values, 31 Dec was the maximum → peak = closing ≈ **₹34,000**.

### 4.4 Closing balance (INR)
Shares held on 31 Dec × closing price × rate:
```
1.50 shares × $260 (31 Dec close) × 87 ₹/$  ≈  ₹34,000
```
Many broker statements print this INR value directly — if yours does, use it and skip the arithmetic.

### 4.5 Gross amount paid/credited during the period (= calendar-year dividends, gross, INR)
Same dividend table as Section 3, but **filtered to Jan–Dec**:
```
Jun 85 + Sep 130 + Dec 175 = ₹390
(the March dividend is EXCLUDED here — it's next year's FA)
```
> Consequence: FA shows ₹390 while Schedule OS shows ₹610. **Different periods by design. Not an error. Do not reconcile them.**

### 4.6 Gross proceeds from sale/redemption
Sold nothing → `0`. (If you did sell, this is Σ sale consideration in INR — and you also have capital gains schedules to fill, which is beyond this workbook.)

---

## 5 — The tax computation: deriving your payable, end-to-end

### 5.1 Assemble total income
```
Salaries (Form 16 item 6)                 16,25,000
Other sources: 3,000 + 15,000 + 610    =     18,610
──────────────────────────────────────────────────
Gross total income                        16,43,610
Deductions (new regime)                           0
Total income → round to nearest ₹10       16,43,610
```

### 5.2 Slab tax (new regime, FY 2025-26 slabs shown — VERIFY CURRENT SLABS)
| Slab | Rate | On 16,43,610 |
|---|---|---|
| 0 – 4,00,000 | nil | 0 |
| 4,00,001 – 8,00,000 | 5% | 20,000 |
| 8,00,001 – 12,00,000 | 10% | 40,000 |
| 12,00,001 – 16,00,000 | 15% | 60,000 |
| 16,00,001 – 16,43,610 | 20% | 43,610 × 20% = 8,722 |
| **Tax** | | **1,28,722** |

(87A rebate: only if total income ≤ ₹12 lakh under the new regime — not applicable in this example, so 0.)

### 5.3 Cess and total
```
Cess = 4% × 1,28,722 = 5,149
Total liability = 1,28,722 + 5,149 = 1,33,871
```

### 5.4 Balance payable
```
1,33,871 − TDS 1,30,000 = 3,871 → pay ₹3,880 (rounding up to the nearest ₹10 is fine; overshoot under ₹10 is ignored)
```

### 5.5 Interest check (why ₹0 in this example)
- 234A: filed before due date → 0
- 234B/234C: shortfall (3,871) < ₹10,000 → no advance-tax obligation existed → 0
- If YOUR shortfall exceeds ₹10,000: advance tax was due in instalments and the portal will add 234B/234C — expected, not a bug. The item-10 dividend breakup (Section 3.4) minimises the 234C bite.

**This pre-computed number is your checksum.** If the portal's Part B-TTI differs materially, one of your entries is wrong — find it before paying.

---

## 6 — Challan values (challan receipt → Taxes Paid schedule)

If the paid challan doesn't auto-attach (common), enter these four fields from the receipt — **copied character-for-character**:

| Receipt label | Example value | Portal field |
|---|---|---|
| BSR code | 0123456 | BSR Code |
| Date of Deposit | 25-Jul → 25/07/YYYY | Date of Deposit |
| Challan No | 12345 | Serial Number of Challan |
| Amount | 3,880 | Amount |

(The receipt's "CIN" is BSR + date + serial concatenated — you don't enter it as one string; the three components go in separately.)
**Verify after saving:** Part B-TTI → Taxes Paid = TDS + challan; Amount Payable = 0.

---

## 7 — Master answer sheet: every manually-entered value at a glance

| # | Portal location | Field | Formula | Example value |
|---|---|---|---|---|
| 1 | Schedule OS → 1a(i) | Dividend income | Σ gross foreign dividends, FY, INR | 610 |
| 2 | Schedule OS → 1b(i) | Savings interest | Σ savings interest, all banks (AIS) | 3,000 |
| 3 | Schedule OS → 1b(ii) | Deposit interest | Σ FD/TD interest (AIS) | 15,000 |
| 4 | Schedule OS → item 10 | Dividend by quarter | Per payment date; force-total to #1 | 85 / 130 / 175 / 220 / 0 |
| 5 | Schedule FA A3 | Date of acquiring | First purchase date | 15/01/YYYY |
| 6 | Schedule FA A3 | Initial value | Σ contributions (cal. yr) × rate | 25,500 |
| 7 | Schedule FA A3 | Peak value | max month-end (shares × price × rate) | 34,000 |
| 8 | Schedule FA A3 | Closing balance | 31 Dec shares × price × rate | 34,000 |
| 9 | Schedule FA A3 | Gross paid/credited | Σ gross dividends, **calendar yr** | 390 |
| 10 | Schedule FA A3 | Sale proceeds | 0 if nothing sold | 0 |
| 11 | Taxes Paid → SAT | BSR / date / serial / amount | Copy from challan receipt | 0123456 / 25-07 / 12345 / 3,880 |

Everything else in the return is either **pre-filled (verify, don't type)** or **zero (confirm through)**.

---

## 8 — Currency conversion cheat-sheet

| Value being converted | Rate to use (strict) | Pragmatic shortcut |
|---|---|---|
| Dividend income (Schedule OS) | SBI TT buying rate on the Rule 115 specified date | Use the broker conversion only as a cross-check |
| FA closing balance | Rate required by the current Schedule FA instructions for the closing date | Broker statement's INR value is a cross-check |
| FA peak value | Rate required by the current Schedule FA instructions for the peak date | Keep the dated valuation and rate evidence |
| FA initial value | Rate required by the current Schedule FA instructions for each acquisition | Keep the lot-level cost and conversion record |

Apply the prescribed method consistently and keep the rate source in your filing archive. Small amounts do not remove the reporting or conversion requirement.

---

*Pair this with the Filing Playbook: the Playbook tells you which screen and which trap; this workbook tells you which number. Between the two, the whole return is derivable from four PDFs and one afternoon.*
