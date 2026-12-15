# Form-to-Offer Automation

This takes an application from a website form and sends the applicant a personalised PDF offer in about a minute. Every step is logged in a Google Sheet.

This repo only explains the project. The Make scenarios, the templates and the sample data are in a private repo, and I can share them on request.

## Why I built it

Applications came in through the website and each one was handled by hand: check the required fields, find the right package and its pricing, copy everything into an offer document with a reference number and a validity date, export it as a PDF, email it, and note in a tracker that it was sent. It was slow, mistakes in amounts and dates crept in, and applicants usually waited until the next working day.

## How it works

The form writes each submission as a new row in Google Sheets. Make looks for new rows every minute.

Before anything is generated, it checks two things: are the required fields filled in, and is the arrangement the applicant picked allowed for their package? If something is missing, the row gets "Missing: ..." and no email goes out. If the combination isn't allowed, the row gets "Invalid combination" and again no email.

If everything is fine, it picks one of two Google Docs templates, Standard or Co-Participation, and fills in the applicant's details with the fees, the escrow split and the payment milestones. The applicant only gets the offer for what they chose. The document is exported as a PDF and emailed, and the reference number is written back to the row, which also marks it as done.

There's also a small second scenario for the website. Right after submitting, the page asks Make for the applicant's reference number and shows it to them.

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

Tools: Squarespace Forms, Google Sheets, Make, Google Docs and Gmail.

## What went wrong and how I fixed it

I started with a "Watch New Rows" trigger. After I deleted some test rows, Make's internal counter was already past those row numbers, so new applications that landed there were simply skipped. I switched to searching for rows that don't have a reference number yet. The reference doubles as the "done" marker.

The form tool changed the sheet layout on me. A new version started inserting submissions at the top and rewrote the header row with its own labels. So the scenario reads columns by position, not by name, and keeps its own marker column.

One applicant got the same email twice because a manual run overlapped with a scheduled one. Turning on sequential processing fixed that.

At one point every new row got the same reference number, because the formula used the position in the search results. Now it's built from the sheet's own row number plus a fixed offset, and the exact same formula is used in the PDF, the email, the sheet and on the website, so they always match.

"Valid for 4 days" had to mean working days, skipping the local weekend. I wrote a formula that adds a different number of days depending on the weekday and checked it for every day of the week.

Timestamps first showed up as raw numbers or in UTC. I set the sheet's time zone, formatted the submission column as date and time, and gave every date formula in Make the same time zone.

Incomplete or not-allowed requests are logged, never emailed. Nobody should get terms that don't apply to them.

Every change was tested with clearly fake rows, and the test rows were deleted after.

## Result

The offer reaches the applicant in about a minute instead of the next working day. No more copy-paste, fewer mistakes in amounts and dates, and the sheet works as a tracker: every row shows its reference number or what was missing.
