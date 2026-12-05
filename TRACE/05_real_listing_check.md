# 05: Check `predict_metric` against real Marktplaats listings

- **Date:** 2026-12-05
- **What I asked the AI:** "do the real price check". I collected 12 Marktplaats listings (link + asking price + Marktplaats
  condition label): [`data/marktplaats_listings.csv`](../data/marktplaats_listings.csv).
- **Problem found while collecting:** **most listings do not state the bike's age**, which `predict_metric` requires.
  The AI could not open the pages itself (marktplaats.nl is blocked by the session's network policy).

## Design, written BEFORE computing anything
**Inputs (assumptions, recorded in the CSV):** Marktplaats condition new → 5, as good as new → 4, used → 3. Type and brand
tier from brand and model name. Age is a **plausible range** instead of a value: used 3–20 years, unless the model name
points to an era (vintage Koga Miyata road racer 25–40; VanMoof Smartbike 8–10; brand-new Giant 0–1; Gazelle CityGo
e-bike 0–5). Listing 4 is excluded (a trader's ad for several bikes "from €80"). That leaves 11 listings.

**Test:** for each listing, the tool's possible fair-value band over the age range =
[0.85 × fair value at age_max, 1.15 × fair value at age_min]. The listing is **consistent** if its asking price lies in that band.
I also compute the **implied age**: the age at which the tool's fair value equals the asking price.

**Pass criterion:** ≥ 8 of 11 listings consistent, and no systematic direction (not all misses too high or too low).
**If it fails:** change only the parameter group the misses point to, fitted on listings 1–6, and re-test on listings 7–12.

**Limits known in advance:** asking prices are not sale prices; the age ranges are wide, so this is a weak test that can
only catch large errors; 11 listings, mostly mid-tier city bikes in one week.

## Results (computed after the design commit `aa90bdd`)
**Round-03 parameters: 7 of 11 consistent, so the criterion (≥ 8) is NOT met.** The misses go both ways:

| # | Listing | Asking | Tool band | Points to |
|---|---|---|---|---|
| 1 | Giant Alight 2, brand new | €899 | €506–805 | mid city new price (€700) too low |
| 5 | Koga Miyata vintage road | €125 | €172–233 | 15% depreciation floor too high |
| 9 | Giant 7-speed, as good as new | €65 | €80–523 | 15% floor too high |
| 11 | VanMoof Smartbike | €850 | €166–310 | no brand-level value retention (cult/premium brands) |

**Change (fitted on listings 1–6 only, as pre-registered):** mid city new price 700 → **850** (≥ 782 needed for #1; one listing,
so thin evidence); depreciation floor 15% → **10%** (≤ ~11% needed for #5).

| Parameters | Calibration (1–6) | Held-out test (7–12) |
|---|---|---|
| round 03 | 3/5 | 4/6 |
| round 05 | 5/5 | **4/6 (no improvement)** |

- #9 still misses, by €0.02 (band now starts at €65.02). I did not tune further, because that would be fitting on the test set.
- #11 VanMoof still misses by about €540.
- The 9/11 total after the change includes the fitted half, so **I do not count it as a pass**.

**Decision:** keep the change, because both halves point the same direction (new mid-range bikes cost more; old bikes can be
worth under 15% of new), but report it as **not validated**. The 4 unit checks still match their expected values
(ordinary check expectation updated: fair ≈ 470 instead of 387).

## What this means for the buyer and the venture
- Verdicts are unreliable for **cult/premium brands** (VanMoof) and **very old bikes**.
- **Most real listings do not state the bike's age**, the tool's most important input. The assistant must ask the seller for the
  year, or the tool needs an age-free method (e.g. comparable listings of the same model). This is the most important limit found so far.
- Q6 runs are replays recorded with the round-03 parameters (noted in the notebook).

