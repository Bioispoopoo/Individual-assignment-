# 03: Pivot from seller pricing to a buyer deal-checking assistant

- **Date:** 2026-12-05
- **My decision and reason (my own words):**
  > "I want to get a bike for myself and i am pretty picky about what kind of bike i want and I don't want
  > to pay too much for it so i would like if there was an app that could help me find a suitable bike"
- **Evidence that also pointed this way:** round 02 showed the seller tool and the model alone disagreeing
  about 2× on the same bike (case 2), and the seller version is used once per sale. A buyer compares many
  listings and has to judge both fit and price.

## What I asked the AI
Turn the product into an assistant for finding good bike deals on Marktplaats / Facebook Marketplace,
for a picky buyer, keeping one predictive task for `predict_metric`.

## What changed
| Part | Before (seller, FairSpoke) | After (buyer, SpokeScout) |
|---|---|---|
| Q1 | Seller-pricing idea variants | Three buyer variants: paste-a-listing app, browser extension, picky-buyer ranking assistant |
| Q2 | FairSpoke | SpokeScout |
| Q4a `predict_metric` | Returns a price range | Takes the listing's **asking price** too; returns fair value, % above/below, **verdict** (good deal / fair / overpriced / suspiciously cheap), suggested offer and warnings (theft, e-bike battery, unknown city) |
| Q4a checks | 3 checks | 4 checks incl. "suspiciously cheap"; expected values worked out by hand before running |
| Q4b | Price → sold within 14 days, seller urgency as confounder | Verdict → buyer acts → good value; **selection bias**: real bargains sell fast, so cheap listings left online over-represent stolen / scam / defective bikes |
| Q5 | Seller prompt | Buyer prompt: tracks requirements, maps brand to tier and description to condition (and says so), cannot browse, theft hand-over to the police's Stop Heling check, **no price figures that don't come from the tool** (fix for the invented "60–75%" in round 02) |
| Q5 code | Validation of 2 fields | Also checks the tool name, required fields, "€" and decimal commas; separates invalid arguments from tool failure; up to 5 steps so two listings can be checked |
| Q6 | Seller cases | 7 buyer cases incl. two-listing comparison, "search Marktplaats for me" (out of scope) and a suspiciously cheap VanMoof with no receipt (risky result) |

The round-02 fix (tool-free prompt for the model-only runs) is kept.
Not changed yet: the Q1 judge (still 0–2 scores) and the assumed base prices.

## Checks
**Offline tool checks (before the API run): all 4 matched the hand-worked expectations.**
| Check | Expected | Actual |
|---|---|---|
| ordinary: mid city bike, 3 y, cond. 4, €250, Leiden | fair ≈ 387, good deal, offer 250 | fair 387, −35%, good deal, offer 250 |
| boundary: premium road, 0 y, cond. 5, €1750 (exactly 50%) | good deal (threshold is strictly < 50%) | good deal, −50% |
| suspicious: premium e-bike, 1 y, cond. 5, €600, Amsterdam | fair ≈ 3740, suspiciously cheap, no offer | fair 3740, −84%, suspiciously cheap, offer None |
| invalid: asking price −50 | ValueError | ValueError: asking_price must be a positive number |

Limit spotted: the boundary case calls a brand-new premium bike at half price a "good deal". A hard 50% threshold
is crude; a new, expensive bike at −50% is arguably as risky as an old one at −55%.

**Full API run (2026-12-05): completed without errors.** Outputs: [`outputs/q6_runs.json`](../outputs/q6_runs.json), [`outputs/q1_runs.json`](../outputs/q1_runs.json).

Q6 against the expectations written before running: **the call decision was right in 7/7 cases.**
- Case 6 (broken tool): "cannot judge the price right now", with **no figures**. The new rule fixed the invented "60–75%" from round 02.
  The model alone called the same bike a "good deal" using invented retail prices.
- Case 7 (VanMoof €450, no receipt, cash only): "suspiciously cheap", "not a bargain", tells the buyer to check the frame number.
  The model alone also caught it from the red-flag words, so the tool adds a number here, not the judgement.
- Case 2: the tool says listing A is a "fair price" (−8%); the model alone says "good deal". Which is right is unknown (assumed prices).
- **Remaining fault:** in case 1 the assistant quotes the tool's €270 offer but then widens it to "€270–€290"; €290 is not
  from the tool, so the "tool figures only" rule is not fully followed.

Q3 is now written from the **actual** Critic output (idea 3, weakness 3: vision AI cannot judge condition from photos, and
weakness 1: people buy a bike once every 3–7 years). This replaces the baseline's claim, made before any run, that "the Critic flagged…".

## Problems found for the next rounds
- **Q1 judge still gives 2/2/0 to nearly everything** (same as rounds 01–02), so Q1 still cannot support a conclusion.
- **Q1 idea 3 does not say "Netherlands"**, and the Founder wrote a US-style model ($ prices, Craigslist, Pinkbike).
  The idea texts need to carry the market context.
- Base prices are still assumed.

