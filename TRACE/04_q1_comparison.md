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

## Results (run 2026-12-05; outputs: [`outputs/q1_runs.json`](../outputs/q1_runs.json))
The full notebook ran without errors (Q1 fresh, Q6 replayed from saved round-03 outputs). The judge's JSON parsed for all 12 outputs.

| Method | Valid crit. | Generic/wrong | Useful rev. | Unsupported (final) | Pairwise wins vs single |
|---|---|---|---|---|---|
| single | 3.0 | 1.0 | 3.75 | 3.5 | 5/8 |
| seq_v1 | 4.5 | 0 | 4.5 | 5.25 | 2/4 |
| seq_v2 | 4.0 | 0 | 4.5 | 0.25 | 1/4 |

- **H1 supported, modestly** (4.5 / 4.0 vs 3.0 valid criticisms; no generic ones for the sequences).
- **H2 strongly supported**: 0.25 vs 5.25 / 3.5 unsupported additions; each `seq_v2` final model has 4–5 `[ASSUMPTION … | test: …]` tags.
- **H3 not supported**: all three methods caught the seller-pays-for-badge incentive problem in idea 4.
- **Surprise:** the blind pairwise judge preferred the single call 5 of 8 times, usually for a bolder strategic pivot.
  So the sequence makes criticism more specific and claims more checkable, but not the strategy better.
- No position bias visible: X won 4 times and Y won 4 times.

## My audit of the judge
- Checked the `seq_v2` final models by hand: the tags are real and specific (e.g. "€4.99 for a 14-day pass | test: fake-door landing page").
- **Judge miss:** `seq_v2` idea 1 mentions "manual RDW stolen-bike lookup guides" untagged, and the judge did not flag it.
  The RDW is the vehicle authority; the stolen-bike check is the police's Stop Heling. So the counts are approximate.
- Compared with rounds 01–03, the comparison now separates the methods instead of giving 2/2/0 to everything.

## Limits
n = 4 ideas × 1 run; the judge is a model (Gemma, also from Google); tagged assumptions are excluded from "unsupported" by design.
**Student hand-check (idea 4, 6 Dec):** "I agree with the judge, all three caught the badge conflict"

