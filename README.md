# Form-to-Offer Automation

**In one line:** a no-code automation that turns a website application form into a personalised PDF offer, emailed to the applicant within about a minute, with every step logged in a Google Sheet.

> This repository explains the project. The full implementation (Make scenarios, templates and sample data) is kept in a private repository and is available on request.

## The problem

A small team was receiving applications through a website form. For each one, someone had to:

1. Read the submission and check that the required fields were filled in.
2. Look up the right package and its pricing.
3. Copy the details into an offer document, give it a reference number and a validity date.
4. Export it as a PDF and email it to the applicant.
5. Note in a tracker that the offer was sent.

This took time, was easy to get wrong, and the applicant often waited until the next working day.

## How it works

- The **website form** writes each submission as a new row in Google Sheets.
- **Make** checks for new rows every minute.
- It checks that the required fields are present and that the chosen arrangement is allowed for the chosen package. Incomplete or not-allowed requests are logged in the sheet and get no email.
- It picks one of two offer templates, **Standard** or **Co-Participation**, and fills it with the applicant's details and the calculated fees, escrow split and payment milestones. Each applicant receives only the offer they chose.
- The offer is exported as a PDF and emailed to the applicant.
- The reference number is written back to the sheet, which marks the row as done.
- A small second automation lets the website show the applicant their reference number right after they submit.

```mermaid
flowchart TD
    A[Website form] -->|new submission| B[(Google Sheet)]
    B --> C{{Make: every minute}}
    C --> D{Data complete and<br/>combination allowed?}
    D -->|yes| T{Arrangement?}
    T -->|Standard| F[Fill Standard offer]
    T -->|Co-Participation| F2[Fill Co-Participation offer<br/>+ escrow split]
    F --> G[Export PDF]
    F2 --> G
    G --> H[Email the offer]
    H --> I[Write reference number to the sheet]
    D -->|missing data| J[Log 'Missing', no email]
    D -->|not allowed| K[Log 'Invalid combination', no email]
```

## Tools

Squarespace Forms, Google Sheets, Make, Google Docs and Gmail.

## Lessons learned

1. **"Watch new rows" can skip submissions.** Searching for rows that have no reference number yet is more reliable.
2. **The form tool can change the sheet layout.** The automation reads columns by position and keeps its own "done" marker.
3. **Duplicate emails.** Running one run at a time stopped the same applicant from getting two emails.
4. **One reference formula everywhere.** The same formula is used in the PDF, the email, the sheet and the website, so they always match.
5. **Business-day validity.** "Valid for 4 days" means working days, with the local weekend skipped.
6. **Never send a wrong offer.** Incomplete requests and combinations that are not allowed are logged instead of emailed.
7. **One time zone.** The sheet and every date use the same time zone, so the submission time, issue date and validity date agree.
8. **Test with fake data.** Every change was tested with clearly fake rows, and the test rows were removed afterwards.

## Results

- The offer reaches the applicant in about a minute instead of the next working day.
- No manual copy-paste and fewer mistakes in amounts and dates.
- The sheet doubles as a tracker: every row shows its reference number or what was missing.
