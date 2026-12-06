# TRACE records

Each record: what I asked the AI for, what changed, and what my check showed.

| # | Record | Summary |
|---|---|---|
| 00 | [00_baseline.md](00_baseline.md) | First one-run answer by the coding agent to the whole brief (baseline) |
| 01 | [01_make_it_run.md](01_make_it_run.md) | Baseline failed at its first API call; switched endpoint and model, first real run, problems found |
| 02 | [02_fix_model_only_comparison.md](02_fix_model_only_comparison.md) | Fix empty model-only answers in Q6: check passed; found tool vs model price disagreement and an unsupported figure after tool failure |
| 03 | [03_pivot_to_buyer.md](03_pivot_to_buyer.md) | Pivot to buyer deal-checking assistant (SpokeScout); tool checks 4/4, Q6 call decisions 7/7; Q3 now based on real Critic output |
| 04 | [04_q1_comparison.md](04_q1_comparison.md) | Q1: countable criteria, different judge, blind pairwise, assumption-tagging extension. H1 modest yes, H2 strong yes, H3 no; single call still wins 5/8 pairwise |
| 05 | [05_real_listing_check.md](05_real_listing_check.md) | Real-listing check: 7/11 (fails criterion); fit on half improved calibration 3/5 to 5/5 but held-out stayed 4/6; most listings lack age |
| 06 | [06_final_fresh_copy_check.md](06_final_fresh_copy_check.md) | Final check: fresh clone + clean install + full run passed; no secrets in Git |
