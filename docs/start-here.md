# Start here: the three projects from the basics

This guide is for someone who has never seen this work. It needs no knowledge of insurance, Python,
SAS or GitHub. It covers everything the three projects share. Each project then has its own guide,
which walks through what was built there.

| Read | Project | In one sentence | Time |
| --- | --- | --- | --- |
| 1 | This page | The ideas and words used everywhere | 20 min |
| 2 | [insurance-analytics-project guide](https://github.com/sahithisarvepalli/insurance-analytics-project/blob/main/docs/beginner-guide.md) | Turns claims files into dashboards with Python and SQL, by itself, every night | 12 min |
| 3 | [sas-analytics-project guide](https://github.com/sahithisarvepalli/sas-analytics-project/blob/main/docs/beginner-guide.md) | Answers the same questions in SAS, and proves that the SAS code ran | 12 min |
| 4 | [sas-modernization-lab guide](https://github.com/sahithisarvepalli/sas-modernization-lab/blob/main/docs/beginner-guide.md) | Practises modern SAS on US health coverage rules, with a study guide | 12 min |

Read them in this order. The Python project is the easiest to see working, the SAS project makes more
sense after it, and the lab goes deeper into SAS itself.

On this page:

1. [The problem](#1-the-problem)
2. [How the three projects fit together](#2-how-the-three-projects-fit-together)
3. [Insurance in five minutes](#3-insurance-in-five-minutes)
4. [Data in ten minutes, with six claims](#4-data-in-ten-minutes-with-six-claims)
5. [How we know the numbers are right](#5-how-we-know-the-numbers-are-right)
6. [Protecting people in the data](#6-protecting-people-in-the-data)
7. [Predicting high-cost members](#7-predicting-high-cost-members)
8. [How the code is managed](#8-how-the-code-is-managed)
9. [The same job in Python and in SAS](#9-the-same-job-in-python-and-in-sas)
10. [What the work taught us](#10-what-the-work-taught-us)
11. [Glossary](#11-glossary)
12. [Check yourself](#12-check-yourself)

## 1. The problem

A company that handles insurance data for many clients receives files from each of them. The files mean
the same thing but look different. One client calls the money column `charges`, another calls it
`Billing Amount`.

Someone has to turn those files into numbers a manager can trust: how many claims, how much money,
which regions, which months. Doing it by hand in a spreadsheet is slow, and a mistake is hard to see.

So each project builds a **pipeline**: a fixed series of steps that a computer runs the same way every
time. Think of a kitchen. Deliveries arrive in different boxes, get checked at the door, are washed and
cut the same way, are cooked by recipe, and are tasted before they go out.

```text
raw file ──► check it ──► one common layout ──► add it up ──► check the totals ──► show it
```

Everything in the three projects is one of those steps, or a way to prove that a step worked.

## 2. How the three projects fit together

| | insurance-analytics | sas-analytics | sas-modernization-lab |
| --- | --- | --- | --- |
| Question | What do claims cost, where, and who may cost a lot? | The same | Which employees count as full-time under US health law, and what coverage were they offered? |
| Language | Python and SQL | SAS | SAS |
| Data | Two public Kaggle files | The same two files | Small made-up files in the repo |
| Runs | Every night, by itself | When a person runs one command | When a person runs one command |
| Result | [Website](https://sahithisarvepalli.github.io/insurance-analytics-project/) | [Website](https://sahithisarvepalli.github.io/sas-analytics-project/) | Excel and PDF reports, and saved logs |

Why do the same job twice? Many insurers run on SAS, a paid product used for decades in regulated work.
Many are also moving to Python, which is free. Building both shows that the business rules matter more
than the tool, and lets one version check the other.

**The data is public.** "Acme Health Plans" and "MedTrust Group" are made-up client names on top of two
[Kaggle](https://www.kaggle.com) files. Kaggle is a website where people share datasets.

| Client | Kaggle file | Rows | Total amount |
| --- | --- | ---: | ---: |
| Acme (`client_a`) | [Insurance charges](https://www.kaggle.com/datasets/mirichoi0218/insurance) | 1,338 | $17,755,825.19 |
| MedTrust (`client_b`) | [Hospital admissions](https://www.kaggle.com/datasets/prasad22/healthcare-dataset) | 55,500 | $1,417,432,041.95 |

Both projects arrive at exactly these totals, separately.

## 3. Insurance in five minutes

You visit a doctor. The doctor asks your insurer for money. That request is a **claim**.

| Word | Meaning | Example |
| --- | --- | --- |
| Member | The insured person | You |
| Provider | Who gave the care | A doctor or a hospital |
| Claim | One request for payment | Your visit on 5 January |
| Billed amount | What the provider asked for | $200 |
| Allowed amount | What the insurer accepts as the price | $150 |
| Paid amount | What the insurer paid | $120 |
| In network | The provider has a price agreement with the insurer | Yes or no |
| Diagnosis code | Why you were treated, as a standard code | `I10` is high blood pressure |
| Procedure code | What was done, as a standard code | `99213` is an office visit |
| Premium | What is paid to have insurance at all | $400 a month |

Two ratios sound alike and are often mixed up:

- **Paid-to-billed** is paid ÷ billed: how much of the bill the insurer paid.
- **Loss ratio** is claims paid ÷ premiums: how much of the income went out again.

None of our files has premiums, so a true loss ratio cannot be calculated. The Python project says
paid-to-billed. The SAS project still uses the name loss ratio for paid ÷ billed.

The Kaggle files are not real claims files. They have one amount per row, and no member ID. So each row
counts as one claim by one member, and the sites use the file's own word, such as "charges". They do
not claim that the money was paid.

## 4. Data in ten minutes, with six claims

Here is a tiny made-up example. The projects do the same with 1,338 and 55,500 rows.

### Tables and keys

A **table** has rows and columns. A **key** is the column that identifies a row.

**Claims**

| claim_id | member_id | date | billed | paid |
| --- | --- | --- | ---: | ---: |
| C1 | M1 | 5 Jan | 200 | 120 |
| C2 | M1 | 20 Jan | 300 | 180 |
| C3 | M2 | 22 Jan | 150 | 90 |
| C4 | M3 | 3 Feb | 1,000 | 700 |
| C5 | M3 | 10 Feb | 400 | 250 |
| C6 | M2 | 15 Feb | 250 | 160 |

**Members**

| member_id | region | age |
| --- | --- | ---: |
| M1 | North | 34 |
| M2 | South | 52 |
| M3 | North | 47 |

`claim_id` is the key of the first table and `member_id` is the key of the second. The region is stored
once per member, not on every claim, so it only has to be corrected in one place.

### Joining

To get the total by region, each claim looks up its member's region. That lookup is a **join**.

| Region | Claims | Paid |
| --- | ---: | ---: |
| North | 4 | 1,250 |
| South | 2 | 250 |
| **Total** | **6** | **1,500** |

### KPIs

A **KPI** (key performance indicator) is a number people watch. From the table above:

- Claims: 6
- Average paid per claim: 1,500 ÷ 6 = 250
- Paid-to-billed: 1,500 paid ÷ 2,300 billed = 65.2%

The ratio divides the two totals. Averaging the six separate percentages would give a small claim the same
weight as a large one.

### Two ways a join goes wrong

1. **A key repeats.** If M1 is in the members table twice, C1 and C2 are counted twice. The report shows
   8 claims and 1,800, and nothing looks broken.
2. **A key is missing.** If M2 is not in the members table, C3 and C6 vanish. The report shows 4 claims
   and 1,250.

Neither gives an error message. That is why the projects check the totals after every join.

### The star schema

For reports, both claims projects arrange the tables as a **star schema**. One **fact table** in the
middle holds what happened. The **dimension tables** around it say who, where and when.

```text
              dim_member (who)
                    │
dim_date (when) ── fact_claims ── dim_provider (where)
```

Any question then has the same shape: pick numbers from the middle and group them by something on the
outside. The whole set of tables is called a **data warehouse**.

### Layers

Data moves through layers, and each layer is allowed to do only its own job.

| Layer | Job | In the lab this is called |
| --- | --- | --- |
| Raw | The file as it arrived | Bronze |
| Clean | One layout, correct types, checked | Silver |
| Ready | Business rules applied, totals worked out | Gold |

If a number is wrong, you walk back one layer at a time until it is right. The problem is in the step
between.

## 5. How we know the numbers are right

A wrong number that looks right is worse than an error message. The two claims projects follow four
habits because of that. The lab has simpler checks, which its own guide describes.

**Stop on bad data.** A client file with the letters `N/A` in the amount column stops the run, and the message
names the column. Nothing is guessed or cut to fit.

**Count at every step.** The number of claims and the total amount must be the same after each step. If
one claim goes missing, the run stops.

**All or nothing.** New tables replace the old ones only after every check passes. This is a
**transaction**. A failed run leaves yesterday's good tables in place.

**Same input, same output.** A member's age depends on today's date, so running last week's job again
could change the results. Each run is therefore given one **run date**, and every step uses it.

There is a fifth habit, about honesty. If a file has no diagnosis codes, the website shows no diagnosis
report. Early versions filled the gap with a placeholder code, and the chart looked like a finding.

## 6. Protecting people in the data

A total can expose one person. Suppose a page says that one hospital had one claim in December, for
$8,330.81. That is not a total. It is somebody's bill.

**Rule 1: hide any group with fewer than 11 claims.** The limit follows the
[US Medicare rule](https://www.hhs.gov/guidance/document/cms-cell-suppression-policy), which does not
allow a count of 1 to 10 to be published.

**Rule 2: hide a second group when subtraction would reveal the first.**

| Region | Real claims | Hide only the small one | Hide one more |
| --- | ---: | ---: | ---: |
| A | 10 | hidden | hidden |
| B | 20 | 20 | hidden |
| C | 50 | 50 | 50 |
| Total | 80 | 80 | 80 |

In the third column anyone can work out 80 − 20 − 50 = 10. In the last column they learn only that A and B
have 30 together. This is called **small cell suppression**.

The data here is public, so nobody was at risk. The rule is there because real claims would need it.

## 7. Predicting high-cost members

Both claims projects also try to predict which members will be **high-cost**, meaning in the top 10% by
total amount. An insurer could offer those people help early.

The method is **logistic regression**. It looks at facts about each person, such as age, region and
smoking, and gives a chance between 0 and 1 that they are high-cost.

### Test on people it has not seen

A student who has seen the exam paper proves nothing. So the members are split:

- 80% are used to learn. This is **training**.
- 20% are held back, and every score comes from them. This is **testing**.

### Why not just report accuracy?

Take 100 members, of whom 10 are high-cost. A "model" that always says no is right 90 times. It is 90%
accurate and finds nobody. So we look at other measures:

| Measure | The question it answers |
| --- | --- |
| Share found (sensitivity) | Of the members who really are high-cost, how many did it flag? |
| Correct flags (precision) | Of the members it flagged, how many really are high-cost? |
| AUC | If you pick one high-cost member and one other, how often does it rank the high-cost one higher? 0.5 is a coin toss and 1 is perfect |

### What we found

| | Acme, Python | Acme, SAS | MedTrust, Python | MedTrust, SAS |
| --- | ---: | ---: | ---: | ---: |
| AUC | 0.98 | 0.95 | 0.50 | 0.50 |
| High-cost members found | 100% | 93% | 51% | 50% |

These are the results of the runs on 22 December 2026.

- **Acme's model works, because the file says who smokes.** In the SAS project, AUC was 0.52 without that
  column and 0.95 with it. One useful column did more than any method could.
- **MedTrust's model is a coin toss.** Its file leaves little to learn from. The websites say so, because
  "this data cannot answer that question" is a real result.
- **The two Acme scores differ** because each project picks its own 20% to test on. Only about 27 people
  in that group are high-cost, so two people more or less move the score.

## 8. How the code is managed

### Git and GitHub

**Git** records every change to a set of files. **GitHub** is a website that stores the record and lets
people review it. A project on GitHub is a **repository**, or repo.

| Step | What it means |
| --- | --- |
| Branch | Make a separate copy of the code to work on. The good copy, `main`, stays untouched |
| Commit | Save a set of changes with a note saying what and why |
| Pull request (PR) | Ask to add the branch to `main`. Others can read every changed line |
| Checks | GitHub runs the tests on the branch by itself |
| Merge | Add the change to `main` after a person approves it |

### CI

**CI** (continuous integration) means that a computer checks every change. On GitHub it is called
**GitHub Actions**. A green tick means the checks passed and a red cross means one failed. The checks
look at style, run the tests and search for passwords saved by accident.

### Tests

A **test** is a small program that runs the real code on a case with a known answer. For the six claims
above, a test would say: the North total must be 1,250. If someone later breaks the join, the test
fails before the change is merged.

### Dev containers

"It works on my computer" is a common problem. A **dev container** is a ready-made computer inside your
computer, with the right tools and versions already installed. It uses a program called Docker. You open
the project in the VS Code editor, choose **Reopen in Container**, and get the same setup as everyone else.

### Passwords

Passwords and keys never go in the code, because the repos are public. GitHub keeps the ones it needs in
a locked store called **Actions secrets**. The SAS password stays on the owner's own computer.

### Configuration, not code

What differs between clients lives in small settings files, such as "Acme calls the amount `charges`". A
new client needs a new settings entry. The program does not change, so the other clients cannot break.

## 9. The same job in Python and in SAS

| Job | Python project | SAS project |
| --- | --- | --- |
| Download | The `kaggle` package | `PROC HTTP`, SAS's web request step |
| Map each client's columns | YAML files | CSV files in `config/` |
| Store the claims | PostgreSQL, a database | SAS datasets, which are files |
| Add up | pandas and SQL | `PROC SQL` |
| Warehouse | DuckDB, a one-file database | SAS datasets |
| Predict | scikit-learn | `PROC LOGISTIC` |
| Draw the site | Python | Python, which only draws numbers SAS worked out |
| A column the file lacks | Stays empty | Gets a placeholder, which the site leaves out |
| Proof that it works | Tests run on GitHub against a real database | Saved logs from real SAS runs, checked by GitHub |

The last row is the biggest difference. Python and PostgreSQL are free, so GitHub can install and run them.
SAS needs a licence, and GitHub has none. So a person runs the SAS code in **SAS OnDemand for Academics**,
SAS's free service for learning. One command saves the **log**, SAS's diary of the run, and sends it to
GitHub. Each log contains a fingerprint of the code that ran, so GitHub can tell if the code changed
afterwards. The SAS guides explain this step by step.

## 10. What the work taught us

These are real problems from the three projects. Each one changed how the code works today.

| What happened | What we do now |
| --- | --- |
| One point on a chart showed a single patient's bill | Groups under 11 claims are hidden, and so is a second group when needed |
| Reports showed charts made of placeholder values | A report is left out when the file has no data for it |
| The model was scored on accuracy, where always saying "no" gets 90% | AUC, share found and correct flags, on people it has not seen |
| Wrong formulas passed every test | Tests compare results with totals worked out by hand |
| Rerunning an old day gave different ages | One run date for every step |
| A failure halfway left a half-filled warehouse | All or nothing |
| "Loss ratio" was used for something else | The Python project renamed it to paid-to-billed |
| Nobody could tell if SAS code had really been run | Every change to the SAS pipelines needs a new log, with fingerprints of the code |

## 11. Glossary

| Term | Meaning |
| --- | --- |
| Aggregate | Add up many rows into a few |
| Airflow | A tool that runs steps in order, on a schedule |
| AUC | How well a model ranks people. 0.5 is guessing, 1 is perfect |
| CI | A computer checks every change |
| CSV | A plain text table, with commas between the columns |
| Dashboard | A page of charts and headline numbers |
| Data warehouse | Tables arranged for reporting |
| DuckDB | A small, fast database in one file |
| ETL | Extract, transform, load: get data, change it, store it |
| Fingerprint (hash, SHA-256) | A short code worked out from a file. Change one letter and the code changes |
| GitHub Pages | Free website hosting from a GitHub repo |
| Key | The column, or columns, that identify a row |
| KPI | A number people watch |
| Log | A program's record of what it did |
| Macro (SAS) | A reusable piece of SAS code with a name |
| pandas | The Python package for working with tables |
| Pipeline | Steps that turn raw data into results |
| PostgreSQL | A free database that enforces rules between tables |
| PROC (SAS) | A ready-made SAS procedure, such as `PROC SQL` |
| Schema | The agreed layout of tables: names, types, keys |
| SQL | The language for asking questions of tables |
| Staging | A holding area for cleaned data before it is used |
| Star schema | One fact table with dimension tables around it |
| Transaction | A change that happens completely or not at all |
| YAML | A text format for settings |

## 12. Check yourself

1. A member appears twice in the members table. What happens to the total by region?
2. Why hide a region with 20 claims when only the region with 10 is too small?
3. A model is 90% accurate at finding the top 10%. Is it good?
4. Why does each run have a run date?
5. Why can GitHub run the Python project but not the SAS one?

Answers:

1. That member's claims are counted twice, so the total is too high, and there is no error.
2. Otherwise the total minus the visible regions gives the hidden number away.
3. You cannot tell. Always saying "no" gets 90% too. Ask for AUC, share found and correct flags.
4. Ages and the calendar depend on the date. With a fixed one, a rerun gives the same results.
5. SAS needs a licence. Python and PostgreSQL are free to install.

Next: the [insurance-analytics-project guide](https://github.com/sahithisarvepalli/insurance-analytics-project/blob/main/docs/beginner-guide.md).
