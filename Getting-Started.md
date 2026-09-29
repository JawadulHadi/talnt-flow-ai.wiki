# Getting Started

## Use the live demo

Open **https://talntflow-ai.vercel.app**. The app loads with demo data: 6 jobs, 12 candidates, 4 team members and a partly completed scorecard.

- **Your changes are saved in your browser only.** Another browser, device or private window starts from fresh demo data.
- **Reset:** the circular-arrow button in the header restores the demo data and **erases your changes**.
- **Themes:** pick Frosted Slate, Frosted Ember, Paper Light or Signal Emerald from the header menu.

## A five-minute tour

1. **Analytics** (`/`): the hiring overview. Every chart updates as candidates move.
2. **Jobs:** click **Add candidate** on *Senior Product Designer*. Attach any PDF named like `jane_doe-CV.pdf` and the name fills in. Add an email and save.
3. Click **N active applicants** on that job card. The pipeline opens filtered to that job.
4. Open your new candidate and move them to **Screened**. Check the **Emails** tab: a feedback email was logged automatically.
5. **Agent:** click **Run agent**. Review the proposals and approve one.
6. **Scorecard:** rate a few questions, then **Download PDF**.

## Run it locally

Prerequisites: **Node.js 22.12+** and npm.

```sh
git clone https://github.com/JawadulHadi/talnt-flow-ai.git
cd talnt-flow-ai
npm install
npm run dev        # http://localhost:3000
```

To use Claude locally, copy `.env.example` to `.env` and set `ANTHROPIC_API_KEY`. Without it, the agent and scorecard use the local engines.

Useful commands:

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server with hot reload |
| `npm test` | Unit tests (Vitest) |
| `npm run lint` | ESLint + Prettier |
| `npx tsc --noEmit` | Type check |
| `npm run build` | Production build |

Next: [[Jobs]] · [[Deployment and Configuration]]
