# Analytics and Metrics

The **Analytics** page (`/`) recalculates the moment anything changes in the pipeline. Here is exactly how each number is computed.

## Headline KPIs

| KPI | Definition |
| --- | --- |
| **Active candidates** | Candidates who are neither rejected nor hired |
| **Time to fill** | For hired candidates: average days from their first stage entry to Hired |
| **Interview → offer** | Candidates who reached Offer Sent or later ÷ candidates who reached Interviewing or later |
| **Offer acceptance** | Hired ÷ candidates who reached Offer Sent or later |

## Charts

| Chart | Definition |
| --- | --- |
| **Time to hire by stage** | Average days spent in each stage, from the stage history. A candidate still in a stage counts up to today. |
| **Hire share by source** | Where hires came from (LinkedIn, Referral, Inbound, Agency) |
| **Pipeline funnel** | Candidates who reached each stage, and the conversion from the previous stage. Rejected candidates count for the stages they reached. |
| **Bottleneck audit** | The stage with the lowest conversion from the stage before it |
| **Channel conversion** | Per source: candidates who reached Interviewing ÷ all candidates from that source |
| **Sourcing ROI** | Per source: total spend, hires, and cost per hire (spend ÷ hires) |
| **Diversity and inclusion** | Share of women, non-binary and under-represented candidates among those who reached each stage |

## Sourcing costs

Each candidate carries the average cost of their channel. It's set when the candidate is added, from a single shared table:

| Source | Cost per candidate |
| --- | --- |
| Inbound | €300 |
| LinkedIn | €1,200 |
| Referral | €2,500 |
| Agency | €9,000 |

## Diversity reporting

Diversity figures use **only voluntary self-identification**:

- Candidates who didn't disclose an attribute are left out of that percentage entirely. They never count towards any group.
- The chart subtitle shows the **disclosure rate**, so you can judge how representative the numbers are.
- Figures are aggregates. Individual self-identification isn't shown anywhere else in the app and is never sent to the AI agent.

See [[Data and Privacy]].
