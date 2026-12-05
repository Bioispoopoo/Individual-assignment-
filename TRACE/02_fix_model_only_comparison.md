# 02: Fix the empty "model without tool" answers in Q6 (IN PROGRESS, not yet verified)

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

**Status:** not yet run. The rerun stopped with
`402 RESOURCE_EXHAUSTED: Your prepayment credits are depleted` from the Gemini API.
The notebook in this commit therefore has no new outputs for this round; the saved
`outputs/` files are still those from round 01.
