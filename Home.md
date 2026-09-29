# TalntFlow AI

TalntFlow AI is a lightweight applicant tracking system (ATS). It has an AI recruiting agent, structured STAR interview scorecards and hiring analytics.

**Live demo:** https://talntflow-ai.vercel.app · **Latest release:** [v1.0.0](https://github.com/JawadulHadi/talnt-flow-ai/releases/tag/v1.0.0) · **License:** [MIT](https://github.com/JawadulHadi/talnt-flow-ai/blob/main/LICENSE)

## Start here

| If you want to… | Read |
| --- | --- |
| Try the app in five minutes | [[Getting Started]] |
| Manage requisitions | [[Jobs]] |
| Move, email, reject or delete candidates | [[Pipeline and Candidates]] |
| Let the AI agent triage your pipeline | [[TalntFlow Agent]] |
| Run structured interviews and export PDFs | [[Scorecards and Deliverables]] |
| Understand every number on the dashboard | [[Analytics and Metrics]] |
| Set up roles and connections | [[Team and Integrations]] |
| Know where data lives and what the AI sees | [[Data and Privacy]] |
| Deploy your own copy | [[Deployment and Configuration]] |
| Understand or change the code | [[Architecture]] |
| Fix a problem | [[FAQ and Troubleshooting]] |
| See what's next | [[Roadmap]] |

## What's in the app

- **Jobs:** requisitions move from Draft to Active to Closed, with live applicant counts.
- **Pipeline:** a Kanban board with five stages, filtered per job. Every move is timestamped and logs the matching candidate email.
- **Candidates:** add with a résumé file, detect duplicate applications, reject with a reason, reactivate, or permanently delete on request.
- **TalntFlow Agent:** reviews the pipeline in a tool-use loop and proposes next steps. Nothing changes until you approve it.
- **Scorecards:** ten weighted STAR questions with a deterministic score and hiring verdict.
- **Analytics:** time to fill, stage velocity, funnel and bottleneck, source ROI and diversity.

## Current limitations

- Data lives in your browser (`localStorage`). There's no shared database or sign-in yet.
- Emails are **logged** on the candidate's record, not delivered.
- Job-board and HRIS integrations are simulated.

See [[Roadmap]] for how these are expected to change.
