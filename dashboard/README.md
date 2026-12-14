# Words first, money later: offline copy and data

- **Live page:** [Words first, money later](https://claude.ai/artifact/5G6CEHCLJZcgXAUEWS1RCS)
- **Offline copy:** [`words_first_money_later.html`](words_first_money_later.html). Download it and open it in a browser; it needs no internet connection.
- **Picture of the timeline:** [`timeline_ten_governments.png`](timeline_ten_governments.png)

Exported 14 December 2026.

## Data behind the page

| File | What it holds | Where it comes from |
|---|---|---|
| [`claims_v0.4.csv`](data/claims_v0.4.csv) | 560 claims coded from government programmes, each with its verbatim Finnish excerpt and page | [project1/1.2_paradigms/coding/](../project1/1.2_paradigms/coding/) |
| [`programme_concepts_v2.csv`](data/programme_concepts_v2.csv) | Mentions of 23 policy concepts per programme, per 10,000 words | Vocabulary tracker, [project1/1.1_vocabulary/](../project1/1.1_vocabulary/) |
| [`funding_13vw.csv`](data/funding_13vw.csv) | State R&D appropriations 1975–2026 (2024–2026 partly preliminary) | Statistics Finland, table 13vw |
| [`government_terms.csv`](data/government_terms.csv) | Each government's programme year and last budget year | Government programmes |
| [`rd_policy_decisions.csv`](data/rd_policy_decisions.csv) | Dated R&D decisions, each with a public source and an excerpt | Public decisions and laws |

## Limits

This is exploratory work. The claims have one coder (Claude) and are not yet validated by a human. Word counts show what governments wrote, not what they meant or did.
