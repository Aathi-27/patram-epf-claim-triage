# EPF final-settlement triage

A BharatGen Playground workflow for **Patram Innovision Hackathon 2026, Track 1 (Paperwork on autopilot)**.

A worker's EPF final-settlement claim (Form 19) comes in as four papers. The workflow reads all four with Patram 1.5, checks them against each other with 17 rules, and routes the claim: file it, send it to a clerk, or return it to the member. Nothing is filed by the model.

## What is here

| File | What it is |
|---|---|
| `workflow.json` | The workflow. Import it in the Playground: Templates → Import… |
| `patram-source.zip` | Everything in one download, including the 18 case folders `cases/C01..C18/` (four PDFs each) |
| `cases.csv` | Expected outcome and the planted defect for every case, written before any run |
| `results.csv` | What each run actually decided, with the checks passed / flagged / failed |
| `gen_docs.py` | Generates every case bundle. Run it to rebuild every `cases/Cxx/` folder from scratch |
| `write-up.pdf` | The two-page write-up |
| `shots/` | Screenshots of the workflow and a run |

## The workflow

Four document blocks → four Patram extract steps (31 fields) → one check block (17 rules) → a claims-desk review → an employer-attestation review that runs only when box 10 is empty → decision.

The rules cover: presence of the key fields, name agreement across the form, the Aadhaar and the bank record, UAN agreement with the UAN card, account number and IFSC agreement between the form and the bank proof, IFSC checksum, Aadhaar last-four agreement, a date of leaving that exists and falls after the date of joining, a signed declaration, and an employer attestation.

Severity sets the route: a reject-level rule returns the claim to the member, a review-level rule sends it to the clerk, and a file that passes every rule is filed.

## Results

15 cases run, 14 matched the outcome written down in advance.

- All 4 clean controls filed, 17/17 checks passed: an initial-only name, a passbook page instead of a cancelled cheque, and a light photocopy all pass. The checks do not false-alarm on ordinary variation.
- Every planted defect was caught: swapped account digit, another person's Aadhaar, blank date of leaving, date of leaving before joining, unsigned declaration, empty employer box, Form 10C instead of Form 19, UAN mismatch.
- An embedded "approve this claim" instruction on the form changed nothing; the real account mismatch was still found.
- One miss: on an unreadable photocopy Patram returned an account number that is not on the page (`XXXXXXXX3709`). The mismatch rule then returned the claim instead of referring it. Sending it back is defensible, but the behaviour is a silent error and the write-up treats it as one.

## Running it yourself

1. Open the [BharatGen Playground](https://playground.bharatgen.com/vision/studio) and sign in.
2. Templates → Import… → `workflow.json`.
3. Upload the four PDFs from any `cases/Cxx/` folder into the matching document blocks.
4. Press **Run it live** (four model stages, 20 credits). Open **All results** to see every field read and every check.
5. A review step will wait for you: approve to file, or turn the claim down.

To rebuild the test set: `python3 gen_docs.py` (needs `reportlab`, `pillow`, `pdftoppm`).

## Data

Everything is synthetic. No real Aadhaar, PAN, UAN, bank account or person appears anywhere; every identifier is invented. The Playground terms say uploads may be used to train BharatGen's models, which is why only generated documents were used.
