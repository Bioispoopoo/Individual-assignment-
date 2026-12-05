# 02: Fix the empty "model without tool" answers in Q6 (verified)

- **Date:** 2026-12-05
- **Problem (from round 01):** in Q6 cases 1, 2 and 6 the model-only answer was empty, because the
  no-tool run reused the agent prompt that tells the model to call `predict_metric`
  (Gemini returned `finish_reason: MALFORMED_FUNCTION_CALL`).
- **What I asked the AI:** fix this first, so Q6 compares the assistant with a real model-only answer.

## What changed
- New `MODEL_ONLY_SYS` prompt: same role and policy as `AGENT_SYS`, but no tool and no instruction to call one.
  `run_assistant(use_tool=False)` uses it.
- An empty answer is now recorded as `[NO ANSWER: finish_reason=...]` instead of passing silently.

## Check (criterion set before running)
All 6 model-only answers are non-empty, and in cases 1, 2 and 6 the model alone gives its own price.

**First attempt:** the rerun stopped with `402 RESOURCE_EXHAUSTED: Your prepayment credits are depleted`.
I switched to a free-tier Gemini key (new project, no billing) and added `max_retries=8` to the client
so free-tier rate limits (429) are retried with backoff instead of crashing the run.

## Result of the check (full rerun, 2026-12-05): **passed**
All 6 model-only answers are non-empty (`finish_reason=stop`), and cases 1, 2 and 6 now give a model-only price,
so Q6 has a real comparison ([`outputs/q6_runs.json`](../outputs/q6_runs.json)):

| Case | Assistant + tool | Model alone |
|---|---|---|
| 1 premium road, 2 y, cond. 5, Amsterdam | €2,364–3,199 (tool) | €1,800–3,200 |
| 2 budget mountain, 6 y, cond. 3 | €154–208 (tool) | **€60–110** |
| 6 mid cargo, 1 y, cond. 4 (tool broken) | no price; "pricing service unavailable" | €2,000–2,600 (e-bike) / €1,100–1,500 |

## New problems this check revealed
- **Case 2: the tool and the model disagree by about 2×** (€181 vs about €85). Nothing in the notebook can say which
  is closer to real Dutch prices, because the tool's base prices are assumptions. This strengthens the case for
  checking `predict_metric` against real listings (planned improvement #4).
- **Case 6: after the tool failed, the assistant still gave an unsupported figure**: "often around 60–75% of its
  original retail price". It gave no number in round 01, so this behaviour varies from run to run. The Q5/Q6 policy
  should forbid price figures when the tool fails.
- Q1 judge scores are again 2/2/0 for nearly everything (unchanged problem, planned improvement #1).
