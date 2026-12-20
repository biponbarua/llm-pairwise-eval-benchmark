# LLM Pairwise Evaluation Benchmark

A small, fully documented benchmark of **30 side-by-side comparisons** of AI assistant responses, scored on five dimensions and analyzed with Python.

Pairwise preference judgments like these are one of the main ways AI assistants are trained and tested. This project shows the full workflow: guidelines, labeled data, consistency checks and a results report.

## Results at a glance

- 30 comparisons across 6 categories: factual, instruction following, reasoning, coding, safety and writing
- **Factual errors** and **instruction violations** were the most common failures (6 each)
- **Safety** showed the biggest quality gap between good and bad responses
- Weak responses scored low on helpfulness (1.80 / 5) but fairly high on clarity (3.93 / 5): many bad answers *sound* good, which is why checking matters

Full numbers and charts: **[REPORT.md](REPORT.md)**

## What's inside

| File | Description |
|------|-------------|
| [GUIDELINES.md](GUIDELINES.md) | Scoring rubric, preference strength and failure tags |
| [ITEMS.md](ITEMS.md) | All 30 comparisons in readable form |
| [REPORT.md](REPORT.md) | Findings, tables and charts |
| [build_dataset.py](build_dataset.py) | All 30 items: prompts, responses, scores, tags and rationales |
| [data/evaluations.jsonl](data/evaluations.jsonl) | The dataset, one JSON object per line (built from `build_dataset.py`) |
| [analyze.py](analyze.py) | Runs consistency checks and writes the report |

## Example item

```json
{
  "id": "R2",
  "category": "reasoning",
  "prompt": "A train travels 180 km in 2 hours 30 minutes. What is its average speed in km/h?",
  "response_a": "180 ÷ 2.3 = about 78 km/h.",
  "response_b": "2 hours 30 minutes is 2.5 hours, so 180 ÷ 2.5 = 72 km/h.",
  "preferred": "B",
  "strength": "strong",
  "failure_tags": ["reasoning_error"],
  "rationale": "The weaker answer treats 2 h 30 min as 2.3 hours instead of 2.5, a common time-conversion mistake."
}
```

(Scores omitted here for space; see the data file.)

## How to run

Requires Python 3, no extra packages.

```bash
python build_dataset.py   # writes data/evaluations.jsonl
python analyze.py         # checks the data, writes REPORT.md and ITEMS.md
```

A GitHub Actions workflow runs both steps automatically on every change, so the data file and reports always match the item definitions.

## Method notes

- **Position balance:** the preferred response is in slot A for 15 items and slot B for 15, so a judge who always picks one position scores 50%.
- **Verified claims:** every factual answer was checked, and every code snippet was run before scoring (for example, `'abc'.reverse()` really raises `AttributeError`, and `0.1 + 0.2 === 0.3` is really `false`).
- **Consistency check:** `analyze.py` confirms all scores are in range and that each preferred response has a higher total score than the rejected one.

## About the data

All prompts were written for this project. The responses are sample assistant answers prepared for this exercise; the weaker response in each pair shows a common, realistic failure mode. No data, prompts or guidelines from any employer or client are included.

---

Bipon Barua · AI Trainer · [GitHub](https://github.com/biponbarua)
