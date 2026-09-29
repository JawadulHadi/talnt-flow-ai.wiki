# TalntFlow Agent

The **Agent** page runs an AI assistant that reviews your pipeline and proposes next steps: stage moves, reminder or feedback emails, and internal notes. **Nothing changes until you approve a proposal.**

## Using it

1. Type a task, or click one of the presets:
   - *Triage the whole pipeline and propose the next step for anyone who is stuck.*
   - *Which candidates in Interviewing need a reminder this week?*
   - *Review the Senior Product Designer pipeline and flag anyone at risk of dropping out.*
2. Click **Run agent**. With Claude connected, a run can take up to a minute.
3. Read the summary, then handle each proposal:
   - **Approve** applies it: moves the stage, logs the email, or adds the note to the candidate's **Team** tab.
   - **✕** dismisses it.
   - **Approve all** applies everything still pending.
4. The **Tool calls** panel shows each step the agent took. **Engine** shows whether Claude or the local rules ran.

If a candidate was deleted or rejected after the run, their proposal is skipped when you approve it.

## How the loop works

```mermaid
sequenceDiagram
  participant You
  participant App
  participant Agent as Claude (server)
  You->>App: Task
  App->>Agent: Task + read-only pipeline snapshot
  loop up to 8 steps
    Agent->>Agent: Pick a tool, read the result
  end
  Agent-->>App: Summary + proposals
  App-->>You: Review list
  You->>App: Approve / dismiss
```

The agent has three **read** tools (pipeline overview, candidate list, one candidate's full record) and three **proposal** tools (stage move, email, note). Proposals are checked before they reach you:

- the candidate must exist and not be rejected
- the stage or email template must be valid
- at most one proposal of each kind per candidate, and 15 in total

## Two engines

| Engine | When it runs | What it does |
| --- | --- | --- |
| **Claude** (`claude-opus-5-5`) | `ANTHROPIC_API_KEY` is set on the server | Reads your free-text task and decides which tools to use |
| **Local triage rules** | No key, or Claude is unreachable (the offline banner shows) | Ignores the task text and applies the fixed rules below |

Local rules, applied to candidates who have waited **3+ days** in their stage:

| Situation | Proposal |
| --- | --- |
| Sourced, match ≥ 75% | Move to Screened |
| Sourced 14+ days, match < 75% | Note: stalled, review and decide |
| Screened, match ≥ 80% | Move to Interviewing |
| Interviewing 7+ days, no reminder in the last 7 days | Send reminder email |
| Offer Sent 5+ days | Note: offer outstanding, follow up |

## Guardrails

- **Approve before apply.** The agent reads a snapshot and can't change anything itself.
- **No rejections.** The agent can't reject anyone. If someone looks like a poor fit, it adds a note so a person decides.
- **Data minimisation.** Contact details (email, phone, links) and voluntary self-identification never reach the model. See [[Data and Privacy]].
- **Bounded runs.** Each run takes at most 8 reasoning steps and returns at most 15 proposals.

## Writing good tasks

- Be specific about scope: a job, a stage, or a time window.
- Say what you want back: "propose reminders", "flag risks", "who should move to interviews".
- The agent only knows what's in the ATS. It can't see calendars, inboxes or LinkedIn.

To enable Claude, see [[Deployment and Configuration]].
