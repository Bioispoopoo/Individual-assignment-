# 01: Make the baseline run with real API calls

- **Date:** 2026-12-05
- **What I asked the AI:** run the baseline unchanged, record what happens, then make the smallest change that lets it run with my Gemini key. Do not change any logic yet.

## Check 1: the baseline, run unchanged
Command: `jupyter nbconvert --execute TRACE/baseline/FINAL_ANSWER_baseline.ipynb`
Result: **failed at the first API call (Q1)**, so it produced no outputs at all:
```
ClientError: 401 UNAUTHENTICATED ... 'reason': 'API_KEY_SERVICE_BLOCKED'
```
Causes found:
1. The baseline sends the key the way the `google-genai` SDK does, which this key setup rejects.
   The same key works through Gemini's **OpenAI-compatible endpoint**
   (`https://generativelanguage.googleapis.com/v1beta/openai/`).
2. The baseline's model `gemini-2.5-flash` is no longer offered to new keys:
   `404 "models/gemini-2.5-flash is no longer available to new users"`.

## What changed
- SDK: `google-genai` → `openai` SDK pointed at Gemini's OpenAI-compatible endpoint.
- Model: `gemini-2.5-flash` → `gemini-3.5-flash`.
- Q5 tool schema rewritten into the OpenAI `tools` format (same JSON schema), and the agent loop now
  returns results as `role: tool` messages. Prompts, temperatures, `predict_metric` and the test cases are unchanged.

## Check 2: full run of the changed notebook
`FINAL_ANSWER.ipynb` ran top to bottom; real outputs saved in `outputs/q1_runs.json` and `outputs/q6_runs.json`.

Problems this run revealed (not fixed in this round):
- **Q1 comparison can't tell the methods apart.** The judge gave both the sequence and the single call
  2 / 2 / 0 on all three ideas (one exception: 1 unsupported addition for the sequence on idea 3).
  A 0–2 scale scored by the same model hits the ceiling.
- **Q6 "model without tool" is broken.** In cases 1, 2 and 6 the model-only answer is empty. Diagnosis:
  the no-tool run still uses the agent's system prompt, which tells the model to call `predict_metric`;
  with no tool available, Gemini returns `finish_reason: MALFORMED_FUNCTION_CALL` and no text.
  So the baseline's "comparison with the model alone" compares against nothing in half the cases.
- **Q3 claims "the Critic flagged…"**, but that text was written before any run. It needs to be checked against
  the real Critic output in `outputs/q1_runs.json`.
- Q6 tool cases worked as expected: correct arguments, the answer quotes the tool's range and says it is
  an estimate, case 4 asks for missing details, case 5 refuses and points to the police, and case 6 reports the failure without inventing a price.
