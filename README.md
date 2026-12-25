# The price of the same AI skill level, falling since 2023

Page: [auerin.com/progress/ai-bubble/](https://auerin.com/progress/ai-bubble/)

What it measures: the lowest price per million tokens (US dollars, as Epoch AI's table prints it) at which an AI model reached a fixed score on one general-knowledge test (MMLU), by model release date. Same skill level, falling price.

- Rows: 4 models, 2023-03-14 to 2025-02-05. Price points are Epoch AI's "lowest inference prices at fixed performance" table; `mmlu_score` is the fixed performance level for that row.
- Headline rate, from Epoch AI's separate five-test study (The plunging price of thought (Emberson and Roodman; five tests: AIME, Chess Puzzles, FrontierMath tiers 1-3, GPQA Diamond, Mystery Game Puzzles), 2026-09): the cost of a given level of AI performance fell about 47% per quarter, or 13x per year, 2023 to 2026. Source: https://epoch.ai/publications/the-plunging-price-of-thought
- Method: figures are copied as Epoch AI prints them. We add no projections and no averages. A GPT-5.6 Luna price point from Epoch is left out because it has no second source (no vendor price page).
- Sources: `source_url` in every row (LLM inference prices have fallen rapidly but unequally across tasks (Cottier, Snodin, Owen and Adamczewski; table of lowest prices at fixed performance), 2025-03).

## Files
- `data.csv`: Columns: model, date, usd_per_1m_tokens, mmlu_score, source, source_title, source_date, source_url.

## Licence and citation
Epoch AI publishes its data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Our compilation (selection, structure, per-row sourcing) is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Each figure belongs to the publisher named in its row and stays under that publisher's own terms; follow the row's source link for those.

Cite as: AGI Meridian, [auerin.com/progress/ai-bubble/](https://auerin.com/progress/ai-bubble/) (price falls section; data as of 2026-11-07).
