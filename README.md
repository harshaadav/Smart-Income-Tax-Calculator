# TaxWise AI: Indian Income Tax Estimator

**Live website:** https://taxwise-india-15.emergent.host/

TaxWise AI is an income tax planning tool for Indian taxpayers, built for **Tax Year 2026-27 (AY 2027-28)**. It shows your tax **slab by slab**, compares the **old and new regimes** side by side, and tells you which one saves you more and by how much. It also comes with a glossary of tax terms and an AI assistant that helps you on the spot.

> The idea, design and implementation are mine. I'm a first-year B.Tech student, and I used Claude AI as a development assistant along the way.

---

## Why I Built This

Most people can't tell whether the old or the new regime is better for them. Tax calculators usually give one final number and don't explain it. I wanted a tool that shows every step, from taxable income to slabs to rebate to cess, and then gives a clear recommendation in plain language.

---

## Features

**Tax calculation**
- Slab-by-slab breakdown for both regimes, with the age-based old-regime slabs (below 60, senior 60-79, super-senior 80+)
- Three-step report: how taxable income is built, tax per slab, and how slab tax becomes the final payable amount
- Section 87A rebate (residents only), including marginal relief in the new regime
- Surcharge with marginal relief, plus 4% health and education cess
- Old vs new regime comparison, a recommendation, and the exact rupee saving
- Break-even insight: how much extra deduction the old regime would need to beat the new one
- Unused deduction headroom shown when the old regime wins

**Income and deductions covered**
- Salary: basic, DA, HRA (8-metro rule), exempt allowances such as LTA, professional tax, family pension
- HRA exemption and 80GG for those who receive no HRA
- 80C, NPS 80CCD(1B), employer NPS 80CCD(2), 80D (self and parents, senior limits), 80E, 80G, 80DD/80U, 80DDB, 80TTA/80TTB
- House property: self-occupied and let-out, with loss set-off rules per regime

**Planning and filing help**
- Advance tax schedule with due dates, installment amounts, overdue status and estimated interest
- Pay-assist that shows payment details and opens the official e-Pay Tax portal. The app never handles money, PAN is masked, and bank details and passwords are never requested
- Local payment record (SQLite) for storing your CRN and payment history
- Optional reminders 5 days before each advance tax due date

**Learning and support**
- **Glossary of terms** so users understand what each field means
- **AI assistant** that asks for missing details one at a time. It never calculates tax itself: it calls the same verified calculation engine through tool calling, so the numbers always come from the code

---

## How It Compares to Other Tax Websites

I compared TaxWise with existing tax calculator websites and focused on what beginners usually miss:

| Typical calculator | TaxWise AI |
|---|---|
| Shows only the final tax | Shows every step and every slab |
| User must pick a regime | Compares both and recommends one |
| Assumes you know the terms | Built-in glossary |
| No help when stuck | AI assistant on the page |

---

## Tech Stack

- **Language:** Python 3
- **AI assistant:** Anthropic Claude API with tool use
- **Storage:** SQLite (payment records)
- **Scheduling (optional):** APScheduler
- **Web:** deployed website linked above

---

## Code Structure

The engine is organised into clear modules:

| Module | Responsibility |
|---|---|
| `config` | Tax year, slabs, limits, advance tax plan |
| `engine` | Slab tax, 87A rebate, surcharge with marginal relief, cess |
| `deductions` | HRA, 80GG, 80TTA/TTB, house property, Chapter VI-A deductions |
| `compare` | Old vs new regime comparison and recommendation |
| `reminders` | Advance tax schedule, interest estimate, reminders |
| `payments` | Pay-assist and SQLite payment records |
| `display` | Indian number formatting and the step-by-step report |
| `inputs` | Validated user input collection |
| `assistant` | AI assistant with tool calling |
| `main` | Menu, demo mode and entry point |

---

## Getting Started

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install anthropic apscheduler
```

The notebook can be run in Jupyter, or exported and run as a script:

```bash
jupyter nbconvert --to script PPCode.ipynb
python PPCode.py            # interactive menu
python PPCode.py --demo     # sample report for a demo user
```

To use the AI assistant, set your API key first:

```bash
export ANTHROPIC_API_KEY="your-key-here"     # Windows: set ANTHROPIC_API_KEY=your-key-here
```

---

## Not Covered

Capital gains and dividends at special rates, 80JJAA, 80GGC, 80CCH (Agniveer), municipal taxes on rented property, HUF income, carried-forward losses, foreign tax credit and AMT. Please verify with a CA for these cases.

---

## What I Learned

- Turning real tax rules into clean, modular Python
- Handling edge cases like marginal relief, age-based slabs and rule differences between regimes
- Designing a validated input flow
- Connecting an AI assistant to trusted code through tool calling, so it explains results without inventing numbers
- Researching existing products and improving on them

---

## Future Improvements

- Capital gains and dividend support
- PDF export of the tax report
- Multiple financial years
- Saving and comparing different scenarios

---

## Disclaimer

This is an **estimate only and not professional tax advice**. Rules and limits change every year, and section numbers are from the Income-tax Act, 1961 (the Income-tax Act, 2025 renumbered them). Verify with the Income Tax Department or a CA before filing.

---

## Author

**Harsha Adav**, First-year B.Tech Student
[GitHub](https://github.com/harshaadav) · [LinkedIn](https://www.linkedin.com/in/harsha-adav-737437432/)

If you found this useful, please give it a star ⭐
