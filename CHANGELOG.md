# Changelog

Version history doubles as the "how far did you move" evidence trail for Merry Shipmas scoring (progress across shipped versions + feedback changes).

## v0.3.0 — 2026-12-14 (feedback #1 response)
- Tester @qinga's feedback: the top FLOP card (82 pts, "in progress") read as joinable, but the blocker was buried in expandable details, and the "Live — join now" filter returned nothing with no explanation.
- Fix: every card now carries a prominent "● Joinable now / ● Not yet" badge; non-joinable cards show the blocker reason directly on the card face (new `blocker`/`blockerEn` data fields, bilingual).
- Status filter options now show per-status counts, and filtering to "Live — join now" with zero results explains that all verified entries are waiting on card-shown blockers instead of showing a bare empty state.

## v0.2.0 — 2026-12-13 (bilingual)
- Full EN/ZH bilingual UI with language toggle (auto-detects browser language; English default for international builders/judges, Chinese for the target user community).
- All 7 seed entries translated (name, summary, why, cost, window, eligibility, steps, expected return); rubric and statuses localized.
- Search now matches both languages.

## v0.1.0 — 2026-12-13 (framework, kickoff day)
- Zero-dependency static app: search, status filter, sorting, score bars, 7-dimension breakdown, expandable details, one-click Markdown action checklist.
- Data model in `data/opportunities.json` (page fetches it, falls back to an embedded snapshot offline).
- Scoring rubric (100 pts): official verification 20 · cost 15 · window 15 · team/funding 15 · allocation clarity 15 · accessibility 10 · effort-vs-reward 10. Hard gates: no official source → unscored; closed → archived; pay-first "airdrops" → scam-filtered.
- Seed data (7 entries): FLOP incentivized testnet 82 (waiting — agent route blocked, reason documented), Project Sphere Genesis 65 (waiting), Teneo 55 (re-verification pending), GenLayer S2 / Asentum S1 / SimpleChain (verification queue, unscored), SHLD.fun (ended — filter example).
- Verification SOP in `docs/verification-checklist.md`; submission plan in `docs/submission-plan.md`.
