# Nano Notebook Deep Research on DeepResearch Bench

Reports written by the Deep Research agent of [Nano Notebook](https://nanonotebook.com) for all 100 tasks of [DeepResearch Bench](https://github.com/Ayanami0730/deep_research_bench) (DRB), with their RACE scores.

| | Overall | Comprehensiveness | Insight | Instruction following | Readability | Source |
|---|---|---|---|---|---|---|
| TerseMind DeepResearch | 56.82 | 58.03 | 58.25 | 56.34 | 51.26 | Leaderboard #1 |
| cellcog-max | 56.72 | 57.06 | 57.67 | 56.58 | 53.81 | Leaderboard #2 |
| LongCat-DeepResearch (Meituan) | 55.25 | 56.21 | 56.48 | 55.18 | 49.96 | LongCat report [1] |
| ChatGPT Deep Research | 54.95 | 55.41 | 55.82 | 54.99 | 51.51 | LongCat report [1] |
| **Nano Notebook Deep Research** | **54.93** | 54.84 | 56.29 | 54.73 | 51.93 | This repository |
| Claude Deep Research | 53.43 | 53.71 | 53.87 | 53.59 | 51.35 | LongCat report [1] |
| Gemini Deep Research | 50.21 | 49.47 | 50.73 | 50.88 | 49.28 | LongCat report [1] |
| Gemini 2.5 Pro Deep Research | 49.98 | 50.01 | 49.92 | 50.22 | 49.58 | Leaderboard |
| OpenAI Deep Research | 47.84 | 48.05 | 46.69 | 49.29 | 47.62 | Leaderboard |
| Perplexity Research | 43.05 | 41.78 | 41.27 | 45.31 | 46.03 | Leaderboard |
| Grok Deeper Search | 41.22 | 39.65 | 38.12 | 44.62 | 45.72 | Leaderboard |

Chinese tasks (1–50): 55.35. English tasks (51–100): 54.51.

Our scores come from our own run of the DRB RACE scorer with the same GPT-5.5 judge the leaderboard uses. Leaderboard rows are the official scores (`data_gpt55`, retrieved 2026-12-11). Re-scoring WhaleCloud's reports on seven tasks with our setup reproduced its official per-task scores within ±0.007. An official evaluation may still differ slightly.

Rows marked "LongCat report" are from Table 6 of [1], which ran the same GPT-5.5 (medium) RACE evaluator on the products as deployed in their official clients; they are not official leaderboard entries, and [1] notes that scored task coverage varies across those systems. Leaderboard rows for Gemini, OpenAI, Perplexity and Grok are earlier product snapshots.

[1] Meituan LongCat Team, *LongCat-DeepResearch Technical Report*, arXiv:2609.36071, 2026. https://arxiv.org/abs/2609.36071

## Files

| Path | Contents |
|---|---|
| `data/nano-notebook-deep-research.jsonl` | The 100 reports, in DRB `raw_data` format: `id`, `prompt`, `article` |
| `results/race_per_task.jsonl` | RACE scores per task (0–1) |
| `results/race_judge_details.jsonl` | The judge's per-criterion scores and analysis for each task |
| `results/race_summary.json` | Averages above |

## System

Nano Notebook Deep Research plans the research, sends researcher agents that search the web and scholarly sources and read them in full, checks the evidence they collect, and writes a cited report. Backbone models: DeepSeek V4 Pro and DeepSeek V4.1 Flash.

## Cost

The same work billed at Claude API list prices costs many times more. Relative to Nano Notebook Deep Research:

| Models | Cost per report |
|---|---|
| **Nano Notebook Deep Research** (DeepSeek V4 Pro + V4.1 Flash) | **1×** |
| Claude Opus 5.5 for the lead agent, Claude Sonnet 5.5 for researchers | ~13× |
| Claude Opus 5.5 for everything | ~22× |
| Claude Fable 5.1 for everything (Anthropic's most capable model) | ~52× |

These ratios reprice the tokens this system used; an agent built on Claude would use a different number of tokens, so they estimate the cost of this workload, not of any Claude product. Claude Deep Research in the Claude apps is billed by subscription and has no per-report price.

A report takes about 13 minutes from request to finished report (median).

## Protocol

- Each DRB prompt was sent verbatim with no added instruction.
- The planner's clarifying questions were answered with its recommended defaults, and the first plan was accepted.
- One run per task, run 2026-12-11 to 2026-12-12. No task was re-run to improve its score.

## License

The reports and scores in this repository are licensed under [CC BY 4.0](LICENSE). Sources quoted in the reports remain under their own terms.
