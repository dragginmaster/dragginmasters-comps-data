# Cinder handoff — Dec 1 CompsAPI wave vetting (Nov 30, 2026)

Don's call: Mike vets the 2 headline tiers (AHM C-628 HO + Bachmann 2-8-2 Mikado HO);
Cinder vets the rest. Don relays this note to Cinder.

## The wave
- 21 CompsAPI searches, no ai_junk filter, sold-only, days=1095, best_offer=1, size=240.
- 4,908 rows, 4,151 unique items. Usage 25/100 for December (75 left for Weeks 2–4).
- Live guide at vetting time: 3,111 comps (fresh fetch, never the local mirror).

## Files (all in ~/workspace/goals/living-comps-price-guide/hidden_files/dec01-2026-wave/)
- `verify_candidates.json` — 2,085 candidates to vet (minus the 2 Mike is doing = 2,083 for Cinder)
- `questionable.json` — 804 questionable (audit pile, not auto-bankable)
- `trash.json` — 1,154 (best-offer 598, train sets 173, parts/shell 127, lots 116, etc.)
- `parked.json` — 39 (incl. 24 Alco-as-brand, 4 artifacts)
- `wave_pool_stats.json` — per-search row counts + bucket totals
- Raw dumps: 21 per-search JSON files in the same folder, also pushed to GitHub
  `api-dumps/2026-11-30/` (commit c2202c5635b85ed88b3d650a7a76c678ef9ddd95)

## What Cinder vets
Every row in `verify_candidates.json` EXCEPT these 2 (Mike's):
- 820300777126 — AHM C-628 HO, Burlington #4355, $10.50
- 960227906225 — Bachmann 2-8-2 Mikado HO, Union Pacific, $49.00
Plus the 804 in `questionable.json` as an audit pile (rule on each, don't auto-bank).

## Vetting rules (Bible — same as always)
- API hit is a lead, never evidence. Every comp needs its sold page + screenshot.
- Price provable from the sold page itself; page beats API.
- Best-offer-accepted = NEVER a comp, even when the final price displays.
- Used requires an explicit tested/working statement in the listing (strict version in force).
  "Appears new, untested, sold as is" files as Used, never New, never reject.
- Road number = painted #-prefixed unit number only, NEVER catalog numbers.
  Title-vs-photo road-number conflict = REJECT.
- Model field = model, not road name. Match existing model strings EXACTLY (grep comps.json first).
- No lots except factory A+B pairings (own tier). No shells/parts/decals/decoders/track/tenders.
- No non-runners (exception: unassembled kits when the seller states they ran/run).
- No charity listings. No typo titles. Control stated-only (unstated → DC with note);
  title-vs-specifics control contradiction = ambiguous, leave out.
- Product line in the brand string ONLY when the listing states it.
- Dates = API `last_sold` UTC date.
- Dedup every candidate against the FRESH live guide before calling it new
  (https://raw.githubusercontent.com/dragginmaster/dragginmasters-comps-data/main/comps.json).
- Screenshots: earliest look per bankable item, scroll_y=0, copied to `shots/<ebayId>.jpg`.

## What to return
- A verified file of bankable comps (comp-row values: model, brand, scale, road,
  control, condition, price, date, ebayId, note, url) + screenshots, ready for a data PR.
- The questionable rulings in the same format as the Nov 23 audit
  (`<card> · <ebayId> · <Brand Model> — <RULING>`).
- Mike vets Cinder's output before anything banks; Don makes the final call.
