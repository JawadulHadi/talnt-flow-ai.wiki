# Pipeline and Candidates

## Stages

Every candidate starts in **Sourced**. Each stage move is timestamped in the stage history and may log an email:

| Stage | Email logged on entry |
| --- | --- |
| Sourced | Application confirmation (when the candidate is added) |
| Screened | Feedback update |
| Interviewing | Interview reminder |
| Offer Sent | Offer letter |
| Hired | — |

> Emails are recorded on the candidate's **Emails** tab. They are not delivered yet; there's no email provider connected.

## Moving candidates

- Drag a card to another column.
- Click the **›** arrow on a card to advance it one stage.
- Open the candidate and click any stage button. Moving backwards is allowed, and the history records it.

## Filtering

- **Search** matches candidate names and roles.
- **Job filter** narrows the board to one requisition. The URL updates (for example `/pipeline?job=job-1`), so you can bookmark or share it.
- **Show rejected** reveals rejected candidates, greyed out, in the stage where they were rejected.

## Adding a candidate

Open **Add candidate** from the Pipeline or Jobs page.

| Field | Notes |
| --- | --- |
| Résumé | Optional PDF or DOCX. Only the **file name** is kept, and it pre-fills an empty name field (`john_doe-CV.pdf` becomes "John Doe"). The file contents are not uploaded or parsed. |
| Full name, Email | Required. The email must be valid. |
| Job | Active jobs only |
| Source | LinkedIn, Referral, Inbound or Agency. This sets the sourcing cost used in ROI analytics. |
| Screening score | 0–100, your initial estimate. It's shown as the match score. |
| Phone, Location, LinkedIn | Optional |
| Voluntary self-identification | Gender and under-represented group. Both default to **Not disclosed**; record them only if the candidate chose to share. See [[Data and Privacy]]. |

The same email can't apply twice to the same job. It can apply to different jobs.

## The candidate drawer

Click a card to open the candidate.

- **Profile:** contact links, résumé file name, skills, strengths and gaps, full stage history, and **Delete candidate data**.
- **Team:** feedback comments with a 1–5 star rating. Notes you approve from the [[TalntFlow Agent]] also appear here, attributed to "TalntFlow Agent".
- **Emails:** the communication log, and buttons to log a confirmation, reminder, feedback or offer email.

## Rejecting and reactivating

1. Pick a reason: Skills mismatch, Experience level, Salary expectations, Withdrew, Position filled, or Other.
2. Click **Reject**. A rejection email is logged. The candidate can't be moved or emailed while rejected.
3. Click **Reactivate** to put them back in the pipeline at the same stage.

Rejected candidates still count in the funnel for the stages they reached, but not as active applicants.

## Deleting a candidate

**Delete candidate data** permanently removes the profile, feedback, emails and scorecard, for example to honour a data-erasure request. It can't be undone, but the **Reset** button still restores the original demo data.
