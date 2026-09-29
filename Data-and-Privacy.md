# Data and Privacy

## Where data lives

- All ATS data — jobs, candidates, feedback, emails, scorecards and the team — is stored in your **browser's `localStorage`**.
- There's no shared server database in v1.0. Each browser and device has its own copy, and colleagues don't see your changes.
- Storage isn't encrypted. Anyone with access to the browser profile can read it.
- Clearing site data, or using a private window, starts you from demo data again.
- The **Reset** button in the header replaces everything with the demo data.

Treat the hosted demo as a demo. Don't enter real candidates' personal data unless you've deployed your own copy with appropriate controls. See [[Deployment and Configuration]].

## Voluntary self-identification

- Gender and under-represented-group fields are **optional** and default to **Not disclosed**.
- Record them only when a candidate chose to share them.
- They're used only for the aggregate diversity chart (see [[Analytics and Metrics]]). They aren't shown on the candidate profile and are never sent to the AI.

## What the AI agent sees

When Claude is enabled, each run sends a snapshot of the pipeline to Anthropic's API.

| Sent | Never sent |
| --- | --- |
| Name, job and role, stage and stage history | Email address |
| Match score and source | Phone number |
| Skills, strengths and gaps | LinkedIn, GitHub and portfolio links |
| Team feedback text and ratings | Location |
| Email types and dates (not the content) | Gender and under-represented-group data |
| Scorecard score and verdict | Résumé file name |
| Rejection status | |

Requests are made with the API key set on the server, under that key's Anthropic account and data policies. The key itself is never sent to the browser.

## Human oversight

- The agent can't change data or reject candidates. A recruiter approves each proposal.
- Notes you approve are attributed to "TalntFlow Agent", so AI-originated content stays identifiable.
- Scorecard verdicts come from a fixed formula, not from the model. See [[Scorecards and Deliverables]].

## Deleting a candidate

**Delete candidate data** in the candidate profile permanently removes the profile, feedback, emails and scorecard from the browser's storage. Use it for data-erasure requests.
