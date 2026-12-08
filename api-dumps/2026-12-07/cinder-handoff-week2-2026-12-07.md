# Cinder handoff — Week 2 CompsAPI wave (Dec 7, 2026)

Don's call Dec 7: Week 2 runs, then package it for Cinder. This note goes to
Cinder (Don relays it). The job is the browser verification pass on the
1,863-item pile below. Nothing is banked yet. Mike vets Cinder's output
before anything banks; Don makes the final call. NOTHING merges or
publishes without Don.

## Where we are

Week 2 searches ran Dec 7, 2026 (25 searches, 3,872 rows, no ai_junk filter).
Triage + decide-pass are done. Usage is 49/100 (51 left for Weeks 3–4).

| Stage | Count |
|---|---|
| Raw API rows | 3,872 |
| Pool unique (cross-search dedupe) | 3,713 |
| Already in the live guide | 136 |
| New candidates | 3,577 |
| Clean candidates (verify_candidates.json) | 1,831 |
| Questionable pile (687, fully decided) | 32 bankable-staged, 655 trash, 0 needs-Don, 0 parked |
| Trash (triage) | 1,059 |
| Parked | 9 |

**Verification pile: 1,863** = 1,831 clean candidates + 32 staged from the
questionable pile. The 32 staged rows carry a STAGED marker and
`page_verified: false`; every staged row has a confirmed scale.

The 32 staged, by tier: Tyco Super 630 HO ×10, Proto 2000 S3 HO ×6,
Rivarossi Heisler HO ×2, Kato SD40-2 N ×2, Model Power FP7 N ×2, plus
singles — AHM 35 Ton HO, Athearn (blue box) GP59 HO, Atlas GP35 N,
Kato ES44AC N, Key Imports Q2 N, Key Imports 2-6-6-6 Allegheny N,
Key Imports Shay HO, Key Imports EMD GP7 HO, Walthers F40PH HO,
Life-Like GP38 HO. 26 of the 32 are tiers with zero guide comps.

Reference DB harvest (local only, NOT pushed — the reference.json PR comes
later, not this job): 431 new rows, 1,694 → 2,125. 194 of the new rows lack
a scale (sweep titles with no HO/N) — scale pass still open, not this job.

## Files (data repo dragginmaster/dragginmasters-comps-data, api-dumps/2026-12-07/)

- `verify_candidates.json` — the 1,831 clean candidates. THIS is the main
  worklist. Guide-row shape (model, brand, scale, road, control, condition,
  price, date, ebayId, note, url) plus API fields.
- `bankable-week2-staged.json` — the 32 staged from the questionable pile.
  Same shape, STAGED marker in every note. Verify these first — they are
  the highest-value rows (26 new tiers).
- `questionable-decisions-2026-12-07.md` — one line per decided questionable
  item (bankable / trash / needs-Don / parked), with reasons.
- `cinder-handoff-week2-2026-12-07.md` — this note.
- The 25 raw search dumps (`<query>_p<page>.json`) — same folder, for
  reference if a row needs its original API record.

## The job

1. Browser pass on the 1,863 (device browser = working eBay route, or your
   VM browser — whichever gets through). Public sold pages need no sign-in.
   If a bot check sticks, stop that item and mark it unverifiable — never dodge.
2. For each item: confirm the sold banner + date, confirm the SOLD price
   (not the current list price — multi-qty listings move), confirm a
   tested/working statement if condition is Used, then screenshot to
   `shots/<ebayId>.jpg` in the dragginmasters-comps-data repo workfile.
3. Dedupe EVERYTHING against the FRESH live guide at build time
   (https://raw.githubusercontent.com/dragginmaster/dragginmasters-comps-data/main/comps.json)
   — never the local mirror. Only genuinely-new items go in the PR.
4. Build the data PR from the verified file + screenshots.

## Vetting rules (Bible — same as always)

- API hit is a lead, never evidence. Every comp needs its sold page + screenshot.
- Price provable from the sold page itself; page beats API.
- Best-offer-accepted = NEVER a comp, even when the final price displays.
  API price below page price = hidden best offer: reject.
- Used requires an explicit tested/working statement in the listing (strict
  version in force). "Appears new, untested, sold as is" files as Used,
  never New, never reject.
- One comp per eBay listing, even multi-qty: a later sale from the same
  listing is never a second comp (Don, Dec 7 — the Kato FEF-3 Dec 4
  re-sale at $227.95 was NOT banked). Multi-qty rows stage at the per-unit
  price.
- Road number = painted #-prefixed unit number only, NEVER catalog numbers.
  Title-vs-photo road-number conflict = REJECT.
- Model field = model, not road name. Match existing model strings EXACTLY
  (grep the live comps.json first).
- No lots except factory A+B pairings (own tier). No shells/parts/decals/
  decoders/track/tenders. No non-runners (exception: unassembled kits when
  the seller states they ran/run). No charity listings. No typo titles.
- Control stated-only. Product line in the brand string ONLY when the
  listing states it.
- Dates = API `last_sold` UTC date.
- Thomas & Friends character engines: OUT (Don, Dec 3). No Thomas in the guide.

## Fixes already applied (do not re-do)

- Atlas U28CG HO (14 rows) was filed as "U28C" by the parser — re-filed to
  U28CG in verify_candidates.json. Verify as U28CG.
- Tyco Super 630 HO (10 staged) and Proto 2000 S3 HO (6 staged) were
  misfiled by the parser (as EA/PA/Hudson/C-630/F9 and PA) — re-filed.
- Life-Like GP15 N never existed (phantom — its only evidence was an Atlas
  GP15-1 listing). Row removed from the reference DB; Atlas GP15 N added
  instead. No Life-Like GP15 rows should appear anywhere — if one does,
  it is a misfile, flag it.
- InterMountain 4-8-2 Mountain N almost certainly never existed (their
  first N steam was the AC-12 Cab Forward, 2010). Zero API rows, nothing
  to verify — do not go looking for it.
- Proto 2000 RS-18 HO is real (2002 Life-Like Canada release) but has zero
  sold history. Zero API rows, nothing to verify.

## Flags on specific items

- 257841442172 (Key Imports 2-6-6-6 Allegheny N, C&O #1645, DCC+Sound,
  Used, $3,000.00, 2026-11-09): brass, big ticket — confirm price, date,
  and the "Runs" test statement from the page.
- 940103443721 (Walthers F40PH HO, Metra, Used, $44.00): sold AS-IS /
  damaged — verify the extent of damage from the sold page before banking.
- 122976461750 (Model Power FP7 N): road filed "Pennsylvania" — the guide
  has both "Pennsylvania" and "Pennsylvania Railroad". Check the lettering
  on the page; belongs with the pending road-name unification questions.
- Multi-qty staged rows (Kato SD40-2s ×21/×9, Key Imports GP7 ×2,
  Atlas GP35 ×2): staged at the per-unit price, one comp per listing.

## What to return

- A verified file of bankable comps + screenshots, ready for a data PR.
- Mike vets Cinder's output before anything banks; Don makes the final call.
  NOTHING merges or publishes without Don.
