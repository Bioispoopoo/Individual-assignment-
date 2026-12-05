# 04: Make the Q1 comparison able to show a difference

- **Date:** 2026-12-05
- **Problem (rounds 01–03):** the Q1 judge gave 2 / 2 / 0 to almost every output, for both the sequence and the
  single call. The comparison could not support any conclusion. The same model (Gemini) judged its own work, and
  idea 3 did not mention the Netherlands, so the Founder wrote a US-style plan ($, Craigslist).
- **What I asked the AI:** start round 04, fixing the Q1 comparison.

## Design, written BEFORE running
**Methods compared (same idea text for all):**
1. `single`: one call producing INITIAL MODEL / WEAKNESSES / REVISED MODEL.
2. `seq_v1`: Founder → Critic → Refiner (unchanged since the baseline).
3. `seq_v2`: extension beyond the course example. The Critic also lists UNSUPPORTED CLAIMS in the Founder's model,
   and the Refiner must remove each one or tag it `[ASSUMPTION: … | test: …]`.

**Ideas:** 4 variants, all naming the Dutch market. Idea 4 contains a deliberate flaw (sellers pay for a "fair price"
badge, a conflict of interest with a buyer-side verdict).

**Judge:** `gemma-4-31b-it` (a different model from the generator `gemini-3.5-flash`), temperature 0, returns **lists**;
Python counts them:
- `valid_criticisms`: weaknesses specific to this venture and correct.
- `generic_or_wrong_criticisms`
- `useful_revisions`: concrete changes in the final model that respond to a weakness.
- `unsupported_additions`: specific claims in the FINAL model (numbers, market sizes, partners, proprietary data)
  not given in the idea and not labelled as assumptions.
Plus a blind pairwise judgement (order randomised, seed 42): `seq_v1` vs `single` and `seq_v2` vs `single`.

**Hypotheses:**
- H1: `seq_v1` and `seq_v2` give more valid criticisms than `single`.
- H2: `seq_v2` has fewer unsupported additions than `seq_v1` and `single`, without fewer valid criticisms.
- H3: on idea 4, the conflict of interest is caught by the sequences more often than by `single`.

**Replay:** Q6 is loaded from its saved real outputs (round 03), labelled REPLAY, so the written Q6 conclusion stays
valid. The round-03 Q1 outputs that Q3 cites are kept as `outputs/q1_runs_round03.json`.

## Results
_Written after the run._
