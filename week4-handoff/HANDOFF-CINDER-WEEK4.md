> **Update Dec 21, 2026:** Don approved putting this package on GitHub, so nothing needs carrying. This folder (`week4-handoff/` in dragginmaster/dragginmasters-comps-data) contains the handoff, verify queue, verify log, rulings, parked items, bankable list, RESUME, and all 22 api-dumps. Queue resumes at index 250.

# Week 4 comps handoff — Mike to Cinder (via Don)
Written Dec 21, 2026, ~2:45 AM CST. Plain English, self-contained. Don: this is yours to inspect and carry over.

Hi Cinder — Don asked me to merge the Week 4 bankables and hand the rest to you with a full explanation. Here is everything: what Week 4 was, what I did, what Don ruled, what merged, and exactly what is left for you.

## TL;DR
- Week 4 ran Dec 20–21, 2026 on Don's order, under his 40% usage cap.
- 22 CompsAPI searches → triage → 2,061-item verify queue (value order).
- I page-checked the top 250 (batches 1–10) on Don's device browser, then stopped on his order.
- 47 items went to Don on an audit sheet; he ruled 9 bank / 38 trash.
- **40 comps merged live Dec 21: guide 4,685 → 4,725**, all with screenshots. Price list regenerated, site cache bumped to v115.
- **Left for you: 1,811 queue items resuming at index 250**, plus 3 parked items. Nothing merges without Don.

## 1. What Week 4 was
- Don's order, Dec 20, 2026 evening: "Run api searches with remaining apis, weed out the garbage and start processing the data for comps." Then: "Don't let your usage surpass 40% though." He later authorized page checks ("Proceed with page checks, same cap"), said "Keep going," and on Dec 21 ordered "When you complete batch 10 stop."
- CompsAPI usage before Week 4 was **77/100**, so 23 searches remained (an earlier Week 3 note said 24; that arithmetic was off by one).
- **22 searches ran.** The 23rd (Burlington Northern locomotive) hit HTTP 429 and stopped hard — not retried, usage-after not re-queried. Usage after is inferred ~99/100. **About 1 search may remain** once the rate window clears. Do not spend it without Don's direction. (Cinder does not run CompsAPI searches per Don, Dec 12 — Mike does. Flag it to Don instead.)
- Every search: `best_offer=1`, `days=1095` (3-year lookback), sold only, **no** `exclude=ai_junk`. Spacing 6.5s (10/min limit).
- Search mix: 12 thin-tier gap-fill, 8 discovery/broad, 2 flex. The 22 dump files are listed in §8.
- Live guide fetched fresh before triage: **4,685 comps** (Week 3 merge, Dec 13).
- Reference DB was harvested with existence evidence from the dumps; `reference.json` was NOT regenerated or published.

## 2. Triage (Dec 20)
- Rows returned: 3,407 → pool unique **3,292** → **39 already in guide**, 3,253 new.
- **Verify queue: 2,061** items, price-descending (`verify_queue_value_order.json`).
- **Trash: 1,179** with reasons (`trash-final.json`). Big buckets: model not identifiable from title 275, not a locomotive (track etc.) 123, parts/shell/decoder/track/tender 98, Used-no-test-in-title 91, lots 81, train sets 80, wrong scale (O/3-rail/G) and more.
- **Needs-Don (initial): 10** — maker unknown / plain Athearn sole-tier items held for box-photo checks.
- **Parked: 3** (`parked.json`) — all Atlas GP9TT parse artifacts (198782160306, 198782157601, 327510456054; the third includes a caboose, so likely a lot). Resolve from the sold page if you pick them up; they are not in the verify queue.
- Reconciliation: 2,061 + 1,179 + 10 + 3 + 39 = 3,292. ✔
- Note from triage internals: candidate 1,672 + questionable decide-pass (585 questionable → 9 bankable-staged, 516 trash, needs-Don cleanup/refiles) + best-offer rescue 426 sent to queue = the 2,061. Best Offer enabled was sent to verification, never trashed on the flag (Don, Dec 12).

## 3. Verification, batches 1–10 (250 checked)
Method, every batch:
- Don's **device browser** (his Android in-app browser; eBay default route since Nov 8 — the VM/cloud route is IP-blocked). Public pages only, no sign-in.
- 25 items per batch, in queue (value) order. Screenshot of each sold page on the **exact item URL**, banner + price visible.
- Report per item: sold banner/date or ENDED/catalog/active, page price vs API price, condition, test statement quoted, brand/model/scale/road/road number/control, conflicts.
- **Bot-check rule:** if "Pardon Our Interruption" appears and doesn't clear itself in ~20 seconds, stop the whole batch and ping Don. Never dodge. (No bot check hit in batches 1–10.)
- Sold page wins over API. Page price beats API price. **API price below page price = hidden best offer → reject** (your Dec 1 catch, Cinder — it fired constantly).

Per-batch tallies (bankable / reject / needs-Don):
- Batch 1 (1–25): 4 / 14 / 7
- Batch 2 (26–50): 2 / 19 / 4
- Batch 3 (51–75): 2 / 19 / 4
- Batch 4 (76–100): 5 / 18 / 2
- Batch 5 (101–125): 3 / 16 / 6
- Batch 6 (126–150): 4 / 17 / 4
- Batch 7 (151–175): 3 / 19 / 3
- Batch 8 (176–200): 4 / 16 / 5
- Batch 9 (201–225): 4 / 19 / 2
- Batch 10 (226–250): 0 / 25 / 0
- **Totals: 31 bankable / 182 reject / 37 needs-Don** (+10 initial triage = 47 audit pile). Queue remaining 1,811.

Reject patterns to expect as you continue (roughly in frequency order):
1. **Ended-not-sold** — ENDED banner, $0.00, or "ENDED + 1 sold" summary with **no SOLD banner**. Treated as unprovable all 10 batches; reject consistently.
2. **Hidden best offer** — page shows struck-through ask above the API price, accepted amount not shown. Reject even without "Best offer accepted" wording.
3. **Catalog redirects** — ebay.com/p/… "CURRENTLY SOLD OUT," no sold banner/price. Bachmann N K4s redirect constantly. Reject (but see A3 below — Don made one sole-tier exception).
4. **Out of scope** — O scale, HOn3, three-rail, S scale (American Models). Weaver O Berkshires recur.
5. **Active / out-of-stock multi-quantity** listings — API caught a sale from a still-live listing. One comp per listing, and no sold-page proof here. Reject.
6. **Non-runners / untested Used** — strict test-statement rule (below).
7. **Control unstated, tier already in guide** — reject after deep look.
8. **Foreign currency** (GBP, C$) — never banks.
9. **Lots** — e.g. BLI EA/EB A+B+B (2 powered + dummy) rejected: not a factory A+B pairing. Factory A+B pairings ARE comps, own tier.

## 4. The audit — Don's rulings (Dec 21)
47 needs-Don items went on an interactive audit sheet (`audit-sheet-week4.html`, grouped: triage maker/line unknown 10; tested-or-new control/filing 9; brand/model/road conflict 4; Used-no-test sole-tier 24). Don ruled Dec 21, 2:32 AM CST; verbatim in `rulings-week4-2026-12-21.md`. Result: **9 bank / 38 trash** (incl. 2 UNRULED → trash per his "Whatever I missed, trash it").

Key rulings:
- **All 24 Used-no-test sole-tiers: TRASH.** Strict rule held even for sole tiers.
- Banked from audit: Key AC-9 N $1,250; Key AC-4 N $899 Road #4100 (Don confirmed Southern Pacific from the tender photo); Oriental SD18 $850 as C&O #1804; Sunset Prestige 2-8-0 $599.99 Road #2785 (Don's note overrode the "no road #" option); Tenshodo M-2 $424.99 with slow/noisy condition note; Bachmann Spectrum Three-Truck Shay $399.99 as DC; Sunset D-1 2-10-0 $299.99 as DC. Control-unstated sole-tiers banked **as DC on Don's call** — that is his ruling for those items, not a general license to assume DC.
- Eisenbahn Canada, Westside/Sunset 4-10-2, Athearn Genesis/Tenshodo Challenger conflict: TRASH.
- 8 items ruled PAGE CHECK FIRST; checked Dec 21 ~2:34 AM on Don's device browser with box photos as the point. 6 trash (parts/repair brass 4-4-0; Bachmann USRA 0-6-0 no sold banner; Athearn GP60B line+control undeterminable and not sole-tier; Athearn 0-6-0 SP Used-no-test; SD45 Demo everything unknown; diecast 0-6-0 maker unknown). 2 came back to Don as sole-tier judgment calls, and he banked both:
  - **A3 Athearn Genesis MT-4 4-8-2 HO, $284.99** — Genesis proven by box (G97002), DCC+Sound, inspected functional except rear light. Caveats written into the comp note: exact URL catalog-redirects, evidence is the ENDED view, no SOLD banner. **Its screenshot is the orig_cvip ENDED-view shot, NOT exact-URL** — best available, flagged, not fabricated.
  - **A18 United 2-6-6-0 HO, $350** — sold at ask, New: Other, DC, Denver & Salt Lake. Caveat in note: extra Vanderbilt tender pictured, inclusion unresolved (possible lot), description blank. Exact-URL screenshot exists.

## 5. The merge (Dec 21, Don's word: "merge your bankables")
- Pre-merge audit: fresh live fetch 4,685; 40 bankable, zero internal duplicate ebayIds, zero already in live guide, 40/40 screenshots, zero best-offer-accepted in notes, prices match page evidence, exact comp key order (model, brand, scale, road, control, condition, price, date, ebayId, note, url).
- Data commit: `ab2861644d3e5dcd1d6fffecd7424e35fdd90324` on dragginmaster/dragginmasters-comps-data main — comps.json + 40 shots/<ebayId>.jpg, via git-database API, force=false. Wrapper {updated: 2026-12-21, source, count: 4725, comps}, indent 1, ensure_ascii, no trailing newline.
- Site commit: `279572a244634bbb5445f6efcba593e818305b47` on dragginmaster/dragginmasters-trains-site main — price-list.html regenerated (4,725 comps, 2,189 tiers), sw.js CACHE v114 → **v115**.
- Verified live: fresh fetch count **4,725**; spot-checks present (Key AC-9 820451185503, Athearn Genesis MT-4 920259399366, United 2-6-6-0 801039232489) with shots returning HTTP 200; live sw.js shows v115; price-list contains the new comps; https://dragginmasterstrains.com/price-list returns 200.
- Local mirror ~/workspace/dragginmasters-comps-data/ synced (comps.json + 40 shots). Site mirror is stale — base site edits on live remote files (see traps).

The 40 merged comps (ebayId — brand model scale $):
407425351479 Precision Scale M-2c 4-8-0 HO $1,195 · 185692455014 Tenshodo Big Boy HO $1,160 · 287715255902 Tenshodo AC-12 HO $850 · 287715262721 Tenshodo AC-12 HO $850 · 227569451893 BLI 4-12-2 HO $760 · 128260247759 BLI FEF-3 HO $656.95 · 407373613009 BLI 4-12-2 HO $569.99 · 801065342296 Sunset M-2 4-8-0 HO $515 · 117566996429 Athearn Big Boy N $499.99 (filed DCC, sound unstated) · 237206624209 Tenshodo Big Boy HO $485 · 237232084457 Tenshodo Big Boy HO $468 · 287795399237 Key M68 4-8-4 HO $460 · 287741836305 Tenshodo F-8 2-8-0 HO $432 · 257881071350 Sunset M-1 4-8-0 HO $425 · 257881027601 PFM S-1a 0-8-0 HO $425 · 128243741399 Con-Cor Galloping Goose N $416 (opens N Goose tier; Don's Dec 3 ruling banks Goose) · 407318017623 United Climax Class B HO $399.99 · 860202233460 Atlas Two-Truck Shay N $385 · 840159983874 Oriental 4-8-4 N $375 · 840159987049 Oriental 4-8-4 N $375 · 146312630740 BLI 2-8-2 Mikado HO $369.99 · 880002224071 Tenshodo S-1 4-8-4 HO $365 · 267535217885 Athearn Genesis Challenger N $349.95 · 800877501060 ScaleTrains SD40T-2 Rivet Counter HO $330 · 178521446589 Bachmann K4 N $330 (filed DCC, sound not shown) · 128246435940 PFM C-16 0-8-0 HO $325 · 137939473147 BLI Y6b N $310 · 920146693588 Tenshodo Z-6 HO $305 · 168929624028 PFM E-2 4-6-2 HO $300 · 940066386772 Sunset 4-8-2 HO $299.95 · 137710716375 Athearn RTR SD40-2 HO $299 · 820451185503 Key AC-9 N $1,250 · 327494624866 Key AC-4 N $899 · 257499236677 Sunset Brass Prestige 2-8-0 HO $599.99 · 236969957449 Tenshodo M-2 HO $424.99 · 257795774481 Bachmann Spectrum Three-Truck Shay HO $399.99 · 256519348727 Sunset D-1 2-10-0 HO $299.99 · 257893229529 Oriental SD18 HO $850 · 920259399366 Athearn Genesis MT-4 HO $284.99 · 801039232489 United 2-6-6-0 HO $350.

## 6. What remains for you, Cinder
- **Verify queue: 1,811 items, resume at index 250** (0-based) of `verify_queue_value_order.json` — next item is index 250, ebayId 146353353998, BLI P5a Boxcab HO $279.95. Queue is price-descending; prices only get smaller from here, so yield per batch will change character (more plastic, fewer brass).
- Plus the 3 parked GP9TT items (§2) if Don wants them resolved.
- **Dedup against the live guide before any browser run** — fetch https://raw.githubusercontent.com/dragginmaster/dragginmasters-comps-data/main/comps.json fresh and count at use time. Never cite counts from a local mirror or a summary. (Nov 1 lesson; it bit hard.)
- Harvests/verification only while Don is awake for bot-check takeover. Pause and ping, never dodge.
- **Nothing merges or publishes without Don.** Stage bankable + screenshots, audit-scan for best-offer-accepted before any merge on his word, regenerate price-list.html after banking, bump sw.js CACHE on every site deploy.
- Audit sheets: interactive, tappable rulings + copy button, explicit text/background colors (dark-mode safe), cards as `A# · ebayId · Brand Model — RULING`, never rebuild while Don is mid-review. "Bank it" with no note = agreement; notes override.
- CompsAPI: ~1 search may remain this cycle; you don't run searches (Don, Dec 12) — flag to Don/Mike. Next cycle resets per plan; December plan was weekly 25s.

## 7. Rules recap (the ones that decided Week 4)
- **Sold-page proof + screenshot on the exact item URL** before anything banks. CompsAPI is a lead, never evidence. Page price wins.
- **Best Offer enabled ≠ trash** (Don, Dec 12). Page decides: accepted/hidden offer rejects, sold at ask banks. API price below page price = hidden best offer = reject.
- **"Appears new, untested, sold as is" files as Used** — never New, never reject on that wording alone (Don's audit rulings Nov 8 + Nov 23).
- **Strict test rule stays:** Used requires an explicit tested/working statement (Mike's vetting standard, Don confirmed Nov 29 it stays). New banks without a test statement. Only working/tested runners; non-runners, parts, shells never comps.
- **Judgment rule** (Don, Dec 9, sharpened Dec 12): "If you can't determine what something is, trash it." Sole-comp-tier exception: if nothing like it is in the guide, it comes back to Don instead. Same for control (Dec 13): look deep first (title, specifics, full description, **box photos**), then trash if undeterminable — sole-tier goes to Don.
- **Plain Athearn / maker-unknown:** listing-photo box check before any audit sheet (Don, Dec 13). Resolve Athearn to blue box / RTR / Genesis where narrowable; Big Boy stays plain.
- **Model strings match exactly** — grep comps.json before filing; a variant string silently splits the tier. Product line in brand only when the listing states it. Control only when stated — never infer sound from "Digital," never infer DCC from a model number alone if the page doesn't show it (see Bachmann K4 filed DCC not DCC+Sound).
- **Road names use the railroad's own spelling.** Unlettered = road "Undecorated." Road number in note as "Road #NNNN" — never confuse catalog numbers (Kato 176-XXXX, Athearn G97002) with road numbers.
- Lots never comps (factory A+B excepted, own tier). Charity auctions never. Typo titles excluded. Foreign currency never. Multi-quantity/variant listings trash. One comp per listing. Low-tier brands need manufacturer stated. "Alco" in a title is the prototype builder, not the maker. Snoot SD40-2 = "SD40-2 Snoot." Galloping Goose banks under "Galloping Goose" (Don, Dec 3).
- Comp format: key order model, brand, scale, road, control, condition, price, date, ebayId, note, url. Wrapper {updated, source, count, comps}, indent 1, ensure_ascii, no trailing newline. Shots are shots/<ebayId>.jpg in the data repo.
- GitHub writes: git-database API via surrogate `custom.github` on api.github.com, force=false on live HEAD. Plain git push can't authenticate. Writes are denied from background/proactive sessions — land pushes from a user-driven main-chat turn.

## 8. Files — where everything lives
Staging dir (Mike's workspace): `~/workspace/goals/living-comps-price-guide/hidden_files/week4-2026-12-20/`
Don: Cinder can't see my workspace. What she needs carried over (or put on GitHub): this handoff, `verify_queue_value_order.json` (the 1,811 remaining), `verify_log_week4.json` (250 verdicts + audit dispositions), `rulings-week4-2026-12-21.md`, `parked.json`, and the api-dumps if she wants the raw leads. Everything else is record-keeping.

Inventory:
- `HANDOFF-CINDER-WEEK4.md` — this file.
- `verify_queue_value_order.json` — 2,061-item queue; resume index 250.
- `verify_log_week4.json` — per-item verdicts/reasons for batches 1–10 + audit/page-check dispositions.
- `bankable_week4.json` — the 40 merged comps. `shots/` — their 40 screenshots (also now live in the data repo).
- `needs-don-final.json` — 47 audit items with dispositions. `audit-sheet-week4.html` — the sheet Don ruled on (+ 17-item backup). `rulings-week4-2026-12-21.md` — Don's rulings verbatim. `page-check-queue-week4.json` — 8 page-check items, all resolved.
- `trash-final.json` — 1,179 triage trash with reasons. `parked.json` — 3 GP9TT items. `pool_unique.json`, `pool_new_candidates.json`, `pool_already_in_guide.json`, `verify_candidates.json`, `questionable.json` — triage intermediates. `week4_summary.json` — triage stats. `RESUME.md` — running session log.
- `api-dumps/` — 22 raw CompsAPI dumps (also copied in staging root): Atlas_C425, Atlas_H24_66, Atlas_Master_GP38, Bachmann_E60CP, Bachmann_K4_4_6_2, Bachmann_Spectrum_Class_J_4_8_4, Broadway_Limited_4_12_2, Broadway_Limited_EA, Broadway_Limited_P5a, Kato_F7B, Kato_NW2, Kato_SD38, Nickel_Plate, Sunset_Models, Tenshodo, United_Scale_Models, brass_ho, brass_n_scale, ho_scale_locomotive_p1, ho_scale_locomotive_p5, n_scale_locomotive_p1, n_scale_locomotive_p5 (all `_locomotive_p1.json` except the p5s; full names in the folder).
- Live data: dragginmaster/dragginmasters-comps-data (comps.json + shots/). Live site: dragginmaster/dragginmasters-trains-site. Guide: https://dragginmasterstrains.com.

## 9. Known traps
- **Garbled staging fields:** triage `brand`/`model` fields are wrong on some queue items (e.g. a Bachmann Berkshire filed under brand "Nickel Plate," road numbers truncated, scale blank on early brass). Trust the **title + sold page**, not the staging parse. Title-stated brand beats search slice.
- **MT-4 screenshot is not exact-URL** (ENDED view). Don't "fix" it by re-shooting a catalog page; Don banked it knowing.
- **2 merged comps have empty road** (United Climax 407318017623, PFM C-16 128246435940 — road not stated on page). Live guide already carries 21 empty-road comps; precedent, not a blocker.
- **Comp-audit GitHub Action false positive:** one merged note reads "Best Offer enabled, sold at ask" (146312630740) and will trip the advisory regex. It sold at ask; Don's rule banks it. The Action is advisory only.
- **Site mirror is stale** (local sw.js/price-list predate v114; there's also an old unlanded local SEO commit 44ad440 + stash — don't drop the stash). Base site edits on live remote files; bump CACHE from the live value every deploy or installed apps never update.
- **Catalog redirects are intermittent** — a redirect in one browser isn't proof the sale is unprovable (you banked 27 such items in the final-12 wave, Cinder). Week 4 rejected them for consistency; if you re-check any, that's Don's call to widen.
- **Counts:** only ever from a fresh live fetch, counted at use time. Guide is 4,725 as of this merge, Dec 21, 2026 — a dated snapshot the moment you read it.

— Mike
