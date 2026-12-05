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

## Results
_Written after computing._
