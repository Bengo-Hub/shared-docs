# Payroll

Payroll in Codevertex ERP calculates Kenyan PAYE, NSSF, SHIF, the Affordable Housing Levy and the
NITA levy, produces payslips and statutory returns, and pays staff by M-Pesa or bank through
Treasury. This page follows a pay month from settings to the ledger. Expense claims, advances,
casual workers and consultants are on [Payroll extras](payroll-extras.md), and the returns you file
are on [Statutory returns](statutory-returns.md).

## How a pay month flows

```mermaid
flowchart TD
    A[Settings: earnings, deductions,<br/>formulas, statutory switches] --> B[HR reviews attendance deductions,<br/>overtime and piece output]
    B --> C[Payroll → Process:<br/>choose period and filters]
    C --> D[Preview: gross, PAYE, NSSF,<br/>SHIF, Housing Levy, net per person]
    D --> E[Run Payroll in the background<br/>with live progress]
    E --> F[Payroll → Payslips:<br/>review the period]
    F --> S[Submit for approval]
    S --> G{Approver decides}
    G -- Reject --> F
    G -- Approve --> H[Disburse period]
    H --> I[Treasury posts the payroll journal]
    H --> J[Treasury pays net pay<br/>by M-Pesa or bank]
    H --> K[Advances, loans, losses and<br/>staff purchases recovered]
    J --> L[Payslips marked published]
    F --> M[Email payslips and file returns]
```

Payroll is part of the HR and payroll plan. Casual workers and consultants are paid outside this run
(see [Payroll extras](payroll-extras.md)); the run covers regular employees on a permanent or
fixed-term contract that is active for the period.

## Payroll settings

Go to **Settings → Payroll**. The tabs are Earnings, Deductions, Benefits, Loans, Formulas, Tax &
Statutory, Per diem and Piece rates.

### Earnings, deductions and benefits

**Settings → Payroll → Earnings** (and the Deductions and Benefits tabs) hold the pay components
you add to employees.

![Earnings settings](assets/settings-payroll-earnings.png)

![Deductions settings](assets/settings-payroll-deductions.png)

![Benefits settings](assets/settings-payroll-benefits.png)

Every company starts with the full Kenyan catalogue of earnings, deductions and benefits, kept up
to date by Codevertex. You do not copy or recreate them:

- **Statutory** items (PAYE, NSSF, SHIF, Housing Levy, NITA) are on for everyone. They follow the
  switches on the **Tax & Statutory** tab.
- Items payroll manages itself, such as basic pay, overtime, loans and claims, are on and locked.
- Everything else, such as allowances, SACCO, HELB and staff benefits, is **Opt-in**: turn it on
  with the **Applies** switch when your company uses it. Then give it to each person it applies to
  on their profile, tab **Earnings and deductions**. Payroll adds earnings to gross pay, taxed or
  not as the item says, and takes deductions after the statutory items, within the legal limit on
  deductions (see [Deduction limits](#deduction-limits)). A deduction never takes net pay below
  zero: payroll takes what is left and the preview shows the rest as not deducted. Turning an item
  off stops it for everyone.
- The **Source** column shows *Platform default* or *Customised*. Editing a platform item saves your
  own values for your company only; **Restore platform default** brings the platform values back.

| Field | What it does |
| --- | --- |
| Title | The name printed on the payslip |
| Fixed Amount, or % of Basic Pay | Either a fixed monthly amount or a percentage of basic pay |
| Employer Fixed Amount, or Employer % of Basic | Deductions only: what the employer adds on top, such as a matched pension |
| Calculation Mode | Deductions only: fixed amount, % of basic or % of gross |
| Registration No | Deductions only: the scheme or SACCO number for the remittance |
| Checkoff | Deductions only: the employer deducts on the employee's behalf and remits it |
| Unit, Rate per Unit, Quantity | Earnings only: pay by days, hours or pieces |
| Non-cash | Benefits only: an in-kind benefit that is taxed but not paid in cash |
| Taxable | Deductions and benefits: whether the amount counts towards PAYE |
| Tax treatment | Earnings: Taxable, Tax free, Gratuity on a contract of 3 years or more, or Gratuity paid into a registered pension scheme (see below) |
| Active, Effective From, Effective To | When the component applies |

#### Gratuity

Gratuity is taxed by the rule its tax treatment names:

- **Gratuity on a contract of 3 years or more.** From July 2026, gratuity on a contract of at least
  three continuous years is tax free up to 31% of the pay earned over the contract. Payroll reads
  the contract dates from the employee's **Contracts** and the pay from their payslips, and taxes
  only what goes over the limit. A shorter contract is taxed in full.
- **Gratuity paid into a registered pension scheme.** Tax free up to KES 360,000 for each full year
  of service. It does not apply to someone who already contributes to a registered pension scheme.

#### Which levies an earning counts for

Each earning counts for PAYE, NSSF, SHIF and the Housing Levy, or not, and is pensionable or not.
Unless set otherwise, a taxable earning counts for all four levies and a tax-free one for none,
which is how payroll has always worked. Only basic pay is pensionable.

Pensionable pay matters for the pension relief. From the December 2026 payroll, the pension
contribution an employee can deduct before tax is capped at 30% of pensionable pay, not of gross
pay. For example, with basic pay of KES 50,000, a house allowance of KES 10,000 and a pension
contribution of KES 20,000, the deductible amount falls from KES 18,000 (30% of 60,000) to
KES 15,000 (30% of 50,000), so PAYE rises by KES 900.

These settings are dated: a change applies from the month you choose, and months already paid
keep what applied to them. Codevertex keeps the national defaults, and your company can set its
own for an earning on **Settings → Payroll → Levy bases**. A change you set for a later month can
be cancelled there with **Cancel** before that month starts; a change already in force stays.

![Levy bases](assets/settings-payroll-levies.png)

### Loans

**Settings → Payroll → Loans** lists the loan products you offer staff: name, interest rate, maximum
amount and repayment period in months. An employee's loan is recovered from pay each month after
PAYE until it is repaid, and then it closes on its own. See
[Payroll extras](payroll-extras.md#salary-advances-and-loans).

### Deduction limits

The Employment Act (Cap. 226) limits what an employer may deduct from wages. Section 19(3) caps all
deductions together at two-thirds of the month's wages, and section 19(1)(h) caps the repayment of a
loan from the employer at half of what is left after the other deductions. Payroll applies both
limits, in this order:

1. PAYE, NSSF, SHIF and the Housing Levy, then the deductions another law requires, such as HELB
   repayments and court orders. These are always taken in full.
2. The other deductions, such as SACCO and union dues.
3. Losses and damages, staff purchases, salary advances and, last, loans from the employer.

What the limits leave unrecovered stays on the loan, advance or purchase balance and is recovered in
later months. The payslip and the run summary show it as **deferred**, so the employee and HR can
see why less was taken. Net pay never goes below zero.

The limits are two-thirds and one half by default, as the Act sets them. On **Settings → Payroll →
Deduction limits** a company can set its own limits (a decimal such as 0.5 or a ratio such as 2/3)
and choose which of its deductions are always taken in full. **Use platform defaults** goes back to
the Act's values.

![Deduction limits](assets/settings-payroll-limits.png)

### Formulas: versioned statutory rates

**Settings → Payroll → Formulas** holds the rate tables the payroll engine uses: PAYE bands for a
primary and a secondary employee, NSSF tiers, SHIF, legacy NHIF, the Affordable Housing Levy and
NITA. Each formula has an effective date, and one formula per type is current.

![Formulas](assets/settings-payroll-formulas.png)

How versioning works:

- When a rate changes, add a new formula with the date it starts. Do not edit a past one: earlier
  months keep the rates that applied to them.
- The formula used for a month is the one in force on that month's date.
- Codevertex keeps the national rates up to date. They are listed as *Platform default* and every
  company uses them, so a new rate applies to everyone from its start date. The rates follow the
  statutory rates approved in Codevertex Treasury.
- If your company needs a different rate, use **Customise** on that formula. Only that formula is
  copied for your company; **Restore** returns you to the national one.
- **Tax Reliefs** at the top of the tab work the same way: personal and insurance relief are on by
  default, and each relief has its own switch.
- If a statutory rate is missing for a period, the run stops with an error naming it. It never
  quietly deducts zero.

The national rates in force are:

| Item | Rate |
| --- | --- |
| PAYE (primary employee) | 10% up to KES 24,000; 25% to 32,333; 30% to 500,000; 32.5% to 800,000; 35% above |
| PAYE (secondary employee) | 35% on the whole amount, with no relief |
| Personal relief | KES 2,400 a month, set under **Tax Reliefs** on the Formulas tab |
| NSSF (from 1 February 2026) | 6% on Tier I up to KES 9,000 and Tier II from 9,001 to 108,000, matched by the employer; at most KES 6,480 each side |
| SHIF | 2.75% of gross pay, at least KES 300 a month, employee only |
| Affordable Housing Levy | 1.5% of gross pay, matched 1.5% by the employer |
| NITA | KES 50 per employee per month, paid by the employer only |
| Per diem | Tax free up to KES 10,000 a day away on duty (from July 2025); payroll taxes what a per diem claim pays above that |
| Fringe benefit tax | Paid by the employer at 30% on the interest a staff loan saves against KRA's market rate for the quarter (9% for October to December 2026) |

Besides personal and insurance relief, these apply under **Tax Reliefs**:

| Relief | Amount |
| --- | --- |
| Pension contribution | Deductible up to KES 30,000 a month and 30% of pensionable pay |
| Mortgage interest | Deductible up to KES 30,000 a month |
| Post-retirement medical fund | Deductible up to KES 15,000 a month; give the employee the **Post-Retirement Medical Fund** deduction |
| Non-cash benefits | Taxed in full once their total reaches KES 5,000 in a month; below that, not taxed |
| Employer meals | The first KES 5,000 a month of meals served in an employer or registered canteen is tax free |
| Affordable Housing Relief | Inactive: repealed from December 2024, when the levy itself became deductible before tax |

A proposed set of PAYE bands from the Tax Laws (Amendment) Bill 2026 is listed as inactive. It is
not law, and it applies only if Codevertex turns it on with a start date once it is enacted.

The **Tax Reliefs** panel on the same tab lists each relief with its status, amount and effective
date. Reliefs that the law repealed are marked inactive, so months after the repeal get no relief
for them.

Example for gross pay of KES 50,000 in a month after 1 February 2026: NSSF is KES 540 on Tier I
(6% of 9,000) plus KES 2,460 on Tier II (6% of 41,000), KES 3,000 in all, and the employer adds
another KES 3,000. SHIF is KES 1,375 and the Housing Levy is KES 750, with KES 750 more from the
employer.

### Tax & Statutory switches

**Settings → Payroll → Tax & Statutory** turns each statutory item on or off for your company:
PAYE, NSSF, SHIF / NHIF, Housing Levy and NITA. All are on by default. A switched-off item is
skipped entirely when payroll runs, and a switched-off NITA gives an empty NITA return. Rates
themselves are on the Formulas tab.

![Tax and statutory settings](assets/settings-payroll-statutory.png)

## What attendance adds to payroll

When you run payroll for a month, the ERP brings in, for each person:

- **Lateness and absence deductions** that HR has approved under **Payroll → Attendance
  deductions** (see [Payroll extras](payroll-extras.md#attendance-deductions)).
- **Overtime pay**: overtime hours (only approved ones when approval is required) times the hourly
  rate times the overtime multiplier.
- **Holiday pay**: hours worked on a national or county public holiday at the holiday multiplier.
- **Piece earnings**: approved piece output for the month.

Overtime, holiday and piece earnings are taxable and appear as separate lines on the payslip.
Overtime and holiday pay only start once **Pay overtime in payroll** is switched on in attendance
settings (see [Time and attendance](time-and-attendance.md)), so turning on attendance never
changes existing payslips by surprise.

The hourly rate comes from the person's shift hours per week (times 52, divided by 12), or the
company's standard monthly hours when no shift is set.

### Piece rates

Go to **Settings → Payroll → Piece rates**. Each rate has a code, a name, the unit (piece, crate,
bag, metre), the rate, optionally a department, and the dates it applies from and to. When a rate
changes, add a new one from the new date; past output keeps the rate it was recorded at.

![Piece rates](assets/piece-rates.png)

### Recording and approving piece output

Supervisors record each person's output per day under **Payroll → Piece Output**: the rate, the
quantity and any quantity rejected by quality control. The paid quantity is the quantity less the
rejects. Output is then approved or rejected in bulk. Approved output is paid in that month's
payroll and marked paid with the payslip, so it is never paid twice.

![Piece output](assets/piece-output.png)

## Running payroll

Go to **Payroll → Process Payroll**. The page walks through four steps: Period, Preview, Run and Disburse.

![Process payroll](assets/payroll-process.png)

1. **Period.** Set the **From Date** and **To Date** of the pay month. Narrow the run if you need to
   by **Employment Type**, **Department** or **Project**; leave them empty for everyone.
2. **Preview.** **Preview Payroll** works out each person's gross pay, PAYE, NSSF, SHIF, Housing
   Levy, total deductions and net pay without saving anything. Check the figures here.
3. **Run.** **Run Payroll** generates the payslips. The run works in the background and the page
   shows a progress bar with how many employees are done, for example "120 of 300 employees (40%)".
   You can leave the page; the run carries on. Only one run per company can be in progress at a
   time, and starting a second one points you to the run already going. If a run stops part way,
   the page shows the reason and a **Run Again** button.
4. **Submit, approve, disburse.** When the run completes, **Submit for approval** sends the month
   to its approvers (your payroll approval workflow under **Settings → Approvals**, or anyone with
   the payroll manage permission when no workflow is set). Once approved, **Disburse Payroll**
   appears for users allowed to pay out. An unapproved month can never be paid. Running the same
   period again puts it back to draft for a new approval, and never changes a payslip already
   paid.

Within each payslip, the engine works out gross pay from basic pay, earnings, benefits, overtime,
holiday and piece pay; takes the statutory deductions; applies PAYE after personal relief; and then
recovers advances, loans, losses and damages and staff purchases, never more than the amount still
outstanding.

## Reviewing and approving payslips

Go to **Payroll → Payslips**. Payslips are grouped by month. Expand a month to see each employee,
and click a row to open that payslip.

![Payslips](assets/payroll-payslips.png)

| Status | Meaning |
| --- | --- |
| Draft | generated by the run, not yet reviewed |
| Pending | waiting for review |
| Approved | signed off and ready to disburse |
| Disbursed | paid out; the month also shows **Published** once Treasury has accepted the payout |

On each month's row:

- **View muster roll** opens the [muster roll](statutory-returns.md#muster-roll) for that month.
- **Submit for approval** sends the month to its approvers; **Approve** or **Reject** appear for
  the person whose step it is.
- **Disburse period** (needs the payroll disburse permission) appears only once the month is
  approved. If some payouts fail, the page says which; disbursing again retries only those, and
  nobody is ever paid twice.
- **Reverse** (needs the payroll disburse permission) is offered while none of the month has been
  paid out yet.

Processing, approving and disbursing are separate permissions, so the person who runs payroll does
not have to be the person who pays it.

### A single payslip

The payslip page shows the earnings, deductions, employer contributions and net pay, with a personal
information strip (payment mode, bank, ID, KRA PIN, SHIF and NSSF numbers, department and region).
**Print / Preview PDF** opens the payslip PDF, from where you can download it, print it or open it
in a new tab.

![Payslip](assets/payslip-detail.png)

### Emailing payslips

From **Payroll → Payslips**, open **Process Payroll → Email Pay Slips**, or go to
**Payroll → Email Pay Slips**.

![Email payslips](assets/payroll-email-payslips.png)

1. Write the **accompanying message** each employee receives.
2. Pick the **Payroll Month**, and a **Send Time** if you want the emails to go later (leave it empty
   to send now).
3. Tick the employees and click **Email Documents**.

Each employee receives their own payslip PDF attached. Only employees with a valid email address on
record receive one.

## Paying staff through Treasury

**Disburse** does three things at once for the month's completed payslips:

1. **Posts the payroll to the books.** Treasury receives the payroll and books the salary cost
   against *Accrued Salary Payable* and *Statutory Deductions Payable*. Gross pay is attributed to
   projects (from [project allocations](payroll-extras.md#labour-cost-and-project-allocations)) and
   to each employee's department cost centre, so budgets see the labour cost.
2. **Pays net pay.** Treasury pays each employee by the channel on their salary details: M-Pesa,
   Airtel Money or bank transfer, with bank transfer used when no channel is set. If your finance
   team requires sign-off on payroll payouts, Treasury holds the batch for finance approval with a
   one-time code, and the result says it is pending finance approval.
3. **Settles recoveries.** Each advance, loan, loss and staff purchase recovered on the payslips is
   updated with the amount repaid. For staff purchases, POS is told so the staff member's credit or
   layaway balance goes down.

When Treasury accepts the payout, the month's payslips are marked **Published**. Disbursing the same
month again does nothing new, so a double click never pays or posts twice.

```mermaid
sequenceDiagram
    participant HR as Payroll (ERP)
    participant T as Treasury
    participant Pay as M-Pesa / bank
    participant POS as POS
    HR->>T: Payroll for the month (gross, deductions, net, allocations)
    T->>T: Post salary journal
    HR->>T: Net pay payout request
    T-->>HR: Accepted, or pending finance approval
    T->>Pay: Pay each employee
    HR->>HR: Mark payslips published, update recoveries
    HR->>POS: Staff purchase recovered
```

When you later pay PAYE, SHIF, NSSF and the Housing Levy, record the payment in Treasury against
*Statutory Deductions Payable*. See
[Vouchers & approvals](../treasury/vouchers-and-approvals.md#paying-staff).

### Reversing a disbursed month

If a month was wrong, it can be reversed as long as none of its payouts has been made yet. Treasury posts the opposite journal, the
recoveries written for that month are undone, and the payslips go back to unpublished and rejected so
they can be corrected and run again. On **Payroll → Process** or **Payroll → Payslips**, open
the month's actions, choose **Reverse** and confirm. Reversal needs the payroll disburse
permission.

## When your plan has no ERP payroll

A company whose plan does not include ERP payroll pays salaries and casual wages through Treasury
payment vouchers instead. One payment voucher can pay several people, one line each, with the
lines on *Salaries and Wages*. See
[Vouchers & approvals](../treasury/vouchers-and-approvals.md#paying-staff).
