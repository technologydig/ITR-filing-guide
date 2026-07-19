# The Complete ITR-2 Filing Playbook
### For salaried individuals in India with foreign ESPP/RSU holdings, bank interest, and no capital gains

*Built from a real, start-to-finish filing session on the Income Tax e-Filing portal (AY 2026-27) and checked against official guidance on 19 July 2026. Portal labels can change. **Every number, name, and date in the examples is illustrative** — a fictional filer holding shares of a fictional "Acme Global Inc." Substitute your own figures throughout. This guide is educational, not professional tax advice; for complex situations, consult a Chartered Accountant.*

---

## Part 0 — Is ITR-2 even your form?

For this guide's salaried, no-business-income audience, you generally need **ITR-2** rather than ITR-1 if ANY of these apply:

- ✅ **You hold foreign shares — even fractional, even unsold, even loss-making.** This is the trap that catches ESPP/RSU employees of US-listed MNCs (Microsoft, Google, Amazon, and the like). Holding a *fraction* of one US-listed share at any point during the year makes Schedule FA disclosure mandatory, and ITR-1 has no Schedule FA.
- You have short-term capital gains, long-term capital gains not eligible for ITR-1, or other capital gains that ITR-1 cannot report
- You have income from more than two house properties
- Your total income exceeds ₹50 lakh
- You are a director in a company, or hold unlisted equity shares

**The key misconception to kill early:** *"I didn't sell anything and made no gains, so I don't need ITR-2."* Wrong for a resident and ordinarily resident filer who must report the holding. Schedule FA is about **holding**, not selling. Foreign-asset non-disclosure can have serious consequences under the Black Money Act. Sections 42 and 43 now contain an exception for non-immovable foreign assets whose aggregate value does not exceed ₹20 lakh, but that penalty exception is not permission to omit a required disclosure. Disclose accurately.

ITR-1 rules changed for AY 2026-27: it can now accommodate income from up to two house properties and limited long-term capital gains under section 112A. Foreign assets or foreign-source income still rule out ITR-1. ITR-2 is not for a filer with business or professional income; that situation usually requires ITR-3.

---

## Part 1 — Five concepts that prevent 90% of the mistakes

### 1.1 Financial Year vs Assessment Year vs Calendar Year
- **FY (Financial Year):** when you earned the income — Apr 1 to Mar 31.
- **AY (Assessment Year):** the year you file for it — FY + 1. (Income of FY 2025-26 → filed in AY 2026-27.)
- **Calendar Year — the Schedule FA quirk:** foreign asset disclosure runs **Jan 1 to Dec 31** (the calendar year ending within the FY). So for FY 2025-26, Schedule FA covers **Jan–Dec 2025**. This means:
  - Purchases/dividends of Jan–Mar of the *current* year go into **next year's** Schedule FA.
  - Your dividend figure in Schedule FA (calendar year) will legitimately differ from the dividend figure in Schedule OS (financial year). **This mismatch is by design. Do not "fix" it.**

### 1.2 New vs Old regime — the quick test
The new regime is the default. Do not choose a regime from a rule of thumb alone: compare both computations using your actual HRA exemption, deductions, home-loan interest, special-rate income, and rebate eligibility. If payroll used the new regime, you may still compare and choose the old regime while filing, subject to the rules that apply to you.
> Under the new regime: no 80C, no 80D, no HRA, no LTA, no 80TTA on savings interest. The one survivor relevant to employees: **80CCD(2)** — employer NPS contribution.

### 1.3 Foreign dividends: report GROSS, in the right head
- US brokers withhold 25% tax on dividends. You must report the **gross** amount (before US withholding) as income in Schedule OS → line **1a(i)**, converted to INR.
- Dividends **reinvested** automatically (DRIP) are still dividends — taxable on receipt even though you never saw cash.
- Eligible foreign tax may be claimed as **Foreign Tax Credit**. Form 67 and Schedules FSI/TR are required, and the official portal guidance says Form 67 must be furnished on or before the section 139(1) return due date. Check the current rule and treaty position; if you do not claim FTC, you still report the gross foreign income.

### 1.4 AIS / 26AS: reconcile BEFORE you file
The **Annual Information Statement** (portal → Services → AIS) shows everything reported about you: salary TDS, bank interest, dividends, MF purchases, LRS remittances. CPC auto-matches your return against it; gaps trigger 143(1)(a) adjustment notices.
- Bank interest is commonly reported and may pre-fill into your return, but AIS can be incomplete or duplicated. Reconcile it with bank records.
- Foreign broker dividends may not appear in AIS. Reconcile them manually from broker statements instead of assuming that a blank AIS means no reportable income. LRS remittances may also appear in AIS.
- MF **purchases** in AIS have no tax impact — only sales create gains.
- "Skipping income the portal didn't pre-fill" is not saving money; it's underreporting with a paper trail pointing straight at you.

### 1.5 Interest math when the shortfall is small
If (total tax − TDS) is **under ₹10,000**, no advance tax was required → **no 234B/234C interest**. File before the due date → no 234A. Meaning: you can comfortably pay the balance at the end of the filing flow with zero extra cost. Fill the dividend **quarterly breakup** (Schedule OS item 10) so the system doesn't assume you received it all in Q1.

---

## Part 2 — Documents to gather (before opening the portal)

| # | Document | Where | What you need from it |
|---|----------|-------|----------------------|
| 1 | **Form 16** (Part A + B + 12BA annexure) | Employer | Gross salary, perquisite breakup, TDS total |
| 2 | **AIS** | incometax.gov.in → Services → AIS | Bank interest, cross-check salary/TDS, dividends |
| 3 | **26AS** | e-File → View Form 26AS | TDS and tax-payment confirmation |
| 4 | **Broker annual statement (calendar year)** | Your plan administrator's portal (Fidelity, Computershare/EquatePlus, E*TRADE, Schwab, Morgan Stanley at Work, etc.) | Purchases with dates & FMV, holdings & value at 31 Dec, dividends + US tax |
| 5 | **Broker Q1 statement (Jan–Mar of current year)** | Same | The dividend paid in Feb/Mar that the annual statement misses (it falls in the FY!) |
| 6 | **Bank interest figures** | AIS usually suffices | Savings + FD interest, per bank |
| 7 | **Aadhaar-linked mobile** | — | For instant e-verification via OTP |
| 8 | **Pre-validated bank account** | Portal profile | For refunds |

**⚠️ The statement-period trap:** broker annual statements run Jan–Dec, but the Indian FY runs to March. A US company paying quarterly dividends (typically ~Mar/Jun/Sep/Dec) has **one payment (Feb/Mar) that only appears in the next quarterly statement**. Pull it before you start, or your Schedule OS dividend total will be short.

---

## Part 3 — Compute your tax BEFORE touching the portal

Never let the portal be the first place you see your number. Build this on paper:

```
  Gross salary (Form 16 item 1d)                    ₹ ________
− Standard deduction                                ₹  75,000   (verify current year's figure)
= Income from Salaries                              ₹ ________
+ Savings interest (all banks, from AIS)            ₹ ________
+ FD/term-deposit interest (from AIS)               ₹ ________
+ Foreign dividends — GROSS, full FY, in INR        ₹ ________
= Gross Total Income                                ₹ ________
− Deductions (new regime: usually 0)                ₹ ________
= Total Income (rounds to nearest ₹10)              ₹ ________

Tax per current new-regime slabs                    ₹ ________
+ Health & Education Cess @ 4%                      ₹ ________
= Total liability                                   ₹ ________
− TDS (Form 16)                                     ₹ ________
= Balance payable / (refund)                        ₹ ________
```

If the portal later shows a materially different number, **stop and find out why** before paying or submitting.

---

## Part 4 — Payment strategy

- **Pay at the end, inside the filing flow.** After all schedules, Part B-TTI shows the exact payable with a **Pay Now** button → pays via net banking/UPI → challan is *supposed to* auto-attach. This is simpler than paying upfront and safe as long as your shortfall is small (see 1.5).
- **Never use "Pay Later."** It files the return with tax outstanding — you can be treated as assessee-in-default and interest accrues. There is no upside.
- **Save the challan receipt PDF immediately.** You need four fields from it: **BSR code, date of deposit, challan serial number, amount.** (You will probably need them — see Part 5, Step 9.)

---

## Part 5 — The portal walkthrough, screen by screen

Path: **e-File → Income Tax Returns → File Income Tax Return → select AY → Online → ITR-2 → Start New Filing.**

Golden rules:
- Verify pre-filled data against your documents; never re-type what's already correct.
- For this narrow worked example, several schedules confirm through at zero. Do not copy that treatment if your facts create income, a loss, a deduction, or a disclosure in one of them.
- The portal saves as you Confirm each schedule; you can leave and resume.

### Step 1 — Filing reason ⚠️ *the portal defaults this wrongly*
Screen: *"Are you filing the income tax return for any of the following reasons?"*
The portal may pre-select **"Seventh Proviso to section 139(1)"** — that branch is for people *below* the taxable threshold forced to file by high-value transactions. If your income is above the basic exemption limit (it is), select:
> **"Taxable income is more than basic exemption limit"** ✅

### Step 2 — Part A General: classification questions
| Question | Answer (typical salaried resident) |
|---|---|
| Residential status | **Resident**; condition: *"in India 182 days or more"* |
| Opting out of new regime u/s 115BAC(6)? | **No** (stays in new regime) |
| Benefit u/s 115H | No (returning NRIs only) |
| Portuguese Civil Code s.5A | No |
| FPI? | **No** (you're an individual, not a Foreign Portfolio Investor) |
| LEI number | Blank (refunds ≥ ₹50 crore only) |
| Representative assessee | No |
| Director in a company | No |
| **Held unlisted equity shares?** | **No** — ⚠️ your foreign ESPP shares are **LISTED** (NYSE/NASDAQ count!). Indian listing is not required. MF units aren't equity shares. |

### Step 3 — Schedule Salary
- Verify pre-fill: gross salary and TDS must match Form 16 **to the rupee**.
- **Salary Exemption questions (all three → No):** Rule 2BB allowances / transport allowance for handicapped / any other exemption — if your Form 16 shows zero exemptions u/s 10 (standard under new regime), the answers are No, No, No. Answering Yes opens amount fields that will contradict your Form 16.
- Fix the classification fields now to pre-empt validation errors later (see Part 6): Nature of employer = **Other/Private**, perquisite type selected with the amount, no dangling empty 17(3) rows.

### Step 4 — Schedule OS (Other Sources) — *manual work required*
1. Expand item 1. Verify pre-filled interest: savings → **1b(i)**, FD/term deposit → **1b(ii)**. Cross-check against AIS.
2. **Add foreign dividends manually** in **1a(i)** — "Dividend income [other than (ii) and (iii)]". Gross, INR, full FY (including the Feb/Mar payment!). Ignore 1a(ii)/(iii) — those are Indian deemed-dividend provisions.
3. Scroll to **item 10 — accrual/receipt information**. Find the row *"Dividend Income referred in Sl.no. 1a(i)"* and spread the dividend across the five period columns (scroll the table horizontally):
   - Upto 15/6 · 16/6–15/9 · 16/9–15/12 · 16/12–15/3 · 16/3–31/3
   - Match each dividend to the period of its **payment date**.
   - If forex rounding makes the breakup total differ from 1a(i) by a few rupees, **adjust one cell** so it totals exactly — the validator checks the sum.
   - Why bother: this prevents notional 234C interest by proving the income arrived through the year, not in April.
4. Everything else (special rates, 89A, race horses 🐎) stays zero. Confirm.

### Step 5 — Confirm-through schedules (zero for this worked example)
**CYLA** (current-year loss set-off) → **BFLA** (brought-forward losses) → **VI-A** (only deductions permitted under your chosen regime; employer NPS under 80CCD(2), for example, can remain relevant in the new regime) → **SI** (special-rate income; grayed-out fields are computed) → **AMTC** (AMT credit) → **EI** (exempt income) → **Tax deferred on ESOP** ⚠️ *do not confuse this with an ordinary ESPP.* The deferral schedule applies only to eligible start-up cases. In this example the ESPP perquisite was already taxed through payroll, so the schedule remains blank.

### Step 6 — Schedule TDS / Taxes Paid
- **TDS 1:** employer row pre-filled — scroll horizontally, verify the TDS total.
- **TDS 2 / TDS 3 / TCS:** may be empty in this example. Verify them against Form 26AS and AIS; bank-interest TDS and LRS-related TCS depend on the applicable thresholds and your facts.
- **Advance/Self-Assessment Tax:** leave empty for now — your challan lands here after payment.

### Step 7 — Part B-TI (income summary)
Nothing to enter, but **verify against your Part-3 worksheet**: salary, other sources, gross total income, total income (rounded to ₹10). If it matches, Confirm.

### Step 8 — Part B-TTI ⚠️ *contains the most dangerous default on the portal*
- Verify: tax → cess → gross liability → TDS → **Amount Payable** ≈ your worksheet.
- **Scroll to the bottom.** The question: *"Do you at any time during the previous year hold, as beneficial owner… any asset (including financial interest in any entity) located outside India…?"* **defaults to No.**
- **Flip it to YES.** Your ESPP/RSU holding makes it Yes. This toggle is what summons Schedule FA — if you never saw Schedule FA in your flow, this is why. Filing with "No" while holding foreign shares = false declaration on the exact question the Black Money Act cares about.
- A red hint *"Ensure Schedule FA is filled if the answer is Yes"* may appear and persist even after FA is filled — verify FA has your saved row; if it does, the warning is cosmetic.

### Step 9 — Pay Now → challan attachment ⚠️ *auto-attach fails often*
- Click **Pay Now**, complete payment (UPI/net banking), download the challan receipt.
- Return to the filing. **If Amount Payable still shows the old figure, the challan did not auto-attach** — a known glitch, especially when payment opens in a new tab. Fix manually:
  - Taxes Paid → *Advance Tax and Self Assessment Tax* → **Add** → enter **BSR code, date, challan serial number, amount** from the receipt → Save → Confirm.
  - ⚠️ Copy BSR/serial **exactly** from the receipt. A typo = CPC can't match the payment = demand notice for tax you already paid.
- Re-check Part B-TTI: Taxes Paid should now include your payment; **Amount Payable = 0**. (A stray ₹1–9 either way is ignored by law.)

### Step 10 — Schedule FA (when it appears after Step 8's Yes)
Foreign equity/debt-interest details are generally reported in **Table A3** in the AY 2026-27 form. A foreign brokerage arrangement may also create a reportable custodial account, and other foreign assets or accounts can require other Schedule FA tables. Check the legal nature of your account and the current form instructions; do not assume A3 is the only applicable table. For recurring purchases in one company, use the form instructions to decide whether a consolidated entry is appropriate.

| A3 field | What to enter | Example (illustrative) |
|---|---|---|
| Country name & code | Where the company is | 2 – United States of America |
| Name of entity | Full legal name | Acme Global Inc. |
| Address of entity | HQ (from investor-relations page) | 100 Example Street, New York, USA |
| ZIP code | HQ ZIP | 10001 |
| Nature of entity | | Listed company (equity shares) |
| Date of acquiring the interest | **First** purchase date in the calendar year (or earlier, if held before) | 15/01/YYYY |
| Initial value of the investment | Aggregate cost of purchases (INR) | 25,500 |
| Peak value during the period | Highest holding value during Jan–Dec (INR) | 34,000 |
| Closing balance | Value at 31 Dec (INR) | 34,000 |
| Gross amount paid/credited during the period | **Calendar-year** dividends, gross (INR) | 390 |
| Gross proceeds from sale/redemption | 0 if nothing sold | 0 |

Leave the other tables blank only after confirming that you do not have the foreign accounts, custodial arrangements, property, trusts, assets, or income they cover.
> If claiming Foreign Tax Credit, also fill **Schedule FSI + Schedule TR** and furnish **Form 67** within the applicable deadline. Schedule FSI may still be relevant to foreign-source income even where no FTC is claimed; follow the current form instructions.

### Step 11 — Preview, Validate, Submit
Run **Proceed to Validation**. Expect classification nits (Part 6). Once clean, download the **preview PDF** and check the final list in Part 7. Then **Submit**.

### Step 12 — e-Verify IMMEDIATELY
Aadhaar OTP, 30 seconds. **An unverified return is legally NOT FILED.** The 30-day verification window is where returns quietly die — do not close the tab between Submit and Verify. Save the acknowledgement number and ITR-V.

---

## Part 6 — Validation error decoder (Category A defects)

These are the classic ITR-2 salary-schedule errors — the pre-fill imports amounts but leaves classification dropdowns empty:

| Error text | Meaning | Fix |
|---|---|---|
| *"Please select from drop down at field Nature of employer"* | Employer type unselected | Schedule Salary → Nature of employer → **Other/Private** |
| *"Description is mandatory if Any Other is selected… perquisites 17(2)"* | Perquisite imported as "Any Other" with no description | Either type a description (e.g., "ESPP and other perquisites as per Form 12BA") **or** pick a named type like *"Stock options (non-qualified) other than ESOP"*. The classification is descriptive; only the total matters — it must equal Form 16/12BA. |
| *"Please select dropdown in profit in lieu of salary 17(3)"* | An empty ₹0 row exists under 17(3) | **Delete the row** (cleanest) or classify it as Any Other/Nil |

After any salary-schedule edit, **re-verify the totals didn't shift** (gross and net must still match Form 16).

---

## Part 7 — Final preview checklist (before Submit)

- [ ] Salary: gross & net match Form 16 exactly
- [ ] Schedule OS: interest matches AIS; foreign dividend present in 1a(i); item-10 breakup totals the dividend
- [ ] Part B-TI: total income matches your worksheet (±₹10 rounding)
- [ ] Part B-TTI: liability correct; **interest 234A/B/C = 0** (if not, find out why); Amount Payable = 0; Refund as expected
- [ ] Challan row present with correct BSR / date / serial / amount
- [ ] Question 19 (foreign assets) = **YES**
- [ ] **Schedule FA Table A3 shows your row(s)** — country, company, values, dividends
- [ ] New regime opt-out = No (unless you deliberately chose old)
- [ ] Bank account for refund is listed and pre-validated
- [ ] Known-harmless quirks: ±₹1 salary difference between TDS schedule (TRACES) and Salary schedule (Form 16); Schedule FA dividend (calendar yr) ≠ Schedule OS dividend (financial yr)

---

## Part 8 — After filing

1. **Confirm status** = "Successfully e-Verified" (e-File → View Filed Returns).
2. **Archive forever, one folder:** ITR-V, full return PDF, challan receipt, Form 16, AIS, broker statements. *Broker statements are your cost-basis proof for whenever you eventually sell — permanent retention.*
3. **Intimation u/s 143(1)** arrives by email in days-to-weeks. Expect payable 0 / refund 0 (or your expected refund). If it shows a demand instead, **don't pay reflexively** — it's usually a challan-matching delay; investigate first.
4. **Diarize for next year:**
   - Jan–Mar purchases + the Feb/Mar dividend → next year's Schedule FA
   - Growing FD interest → banks start TDS past the threshold
   - If you **sell** foreign shares → capital gains with FMV-on-purchase-date cost basis (the perquisite already taxed via payroll sets your basis), plus Schedule FA sale columns — a bigger filing; budget time or get help

---

## Appendix — The 10 traps, ranked by damage potential

| # | Trap | Damage | Antidote |
|---|------|--------|----------|
| 1 | Foreign-assets question defaulting to **No** → Schedule FA never appears → false declaration | Black Money Act exposure | Part 5, Step 8 — flip to Yes, verify FA row in preview |
| 2 | Submitting without e-verifying | Return legally not filed | Verify immediately after submit |
| 3 | "No gains, so ITR-1 is fine" | Wrong form, no FA disclosure | Part 0 |
| 4 | Omitting AIS-reported interest ("portal didn't ask") | 143(1)(a) notice + interest | Part 1.4 |
| 5 | Challan paid but not attached | Demand notice for tax already paid | Part 5, Step 9 — manual entry, copy BSR/serial exactly |
| 6 | Missing the Feb/Mar foreign dividend (statement-period gap) | Underreported income | Part 2, document #5 |
| 7 | Filing-reason default (Seventh Proviso) | Wrong basis of filing | Part 5, Step 1 |
| 8 | "Unlisted equity shares = Yes" for NYSE-listed ESPP | Wrong disclosure, extra schedules | Part 5, Step 2 |
| 9 | Filling "Tax deferred on ESOP" because you have an ESPP | Bogus start-up deferral claim | Part 5, Step 5 |
| 10 | Reporting net (post-US-tax) dividends | Underreported income | Part 1.3 |

---

*Filed calmly, disclosed fully, verified immediately — that's the whole game. Good luck.* 🇮🇳
