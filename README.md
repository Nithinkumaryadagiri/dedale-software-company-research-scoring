# Software Company Research Scoring Framework

Synthetic-data learning project built in December 2026 to practise the skills in the Dedale Intelligence Investment and Strategy Analyst Intern job description. It uses invented demo records only, not real company or user data.

## What it does
- Built a scoring framework for software firms across growth, retention, pricing power, moat and execution risk.
- Weighted evidence by source quality and recency, preventing stale or weak claims driving investment views.
- Compared public and private peers on normalised KPIs, highlighting where business models truly differ.
- Produced ranked shortlists with supporting evidence, open questions and risks for analyst review.

## Architecture
```mermaid
flowchart LR
  A[Synthetic records] --> B[Validation and scoring]
  B --> C[Ranking and flagging]
  C --> D[Report with monitoring guardrails]
  D --> E[Human review before action]
```

## Run
```bash
python3 main.py
python3 test_main.py
```

## Metrics and monitoring
- Mean score and flagged share tracked per run; drift check compares weekly means.
- Guardrail: flagged cases need human review; scores never trigger action alone.
- Limitations: synthetic data, simple weights, no production integration yet.
