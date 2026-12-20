# Changelog

Version history doubles as the "how far did you move" evidence trail for Merry Shipmas scoring (progress across shipped versions + feedback changes).

## v0.5.8 — 2026-12-20 (extension-window refresh: Dec 19–20 verified results)
- The event deadline was extended by the organizers to 2026-12-21 16:59 JST (Luma update email, Dec 19), after the Dec 19 submission (receipt AIRDROP-SCOUT-3B4D23-R1). This refresh uses the extension window to bring the live data current for judging (Dec 21–23) instead of leaving a Dec 18 snapshot.
- Elyon Dec 19 close: 2,864 PTS / #9,784 (+574 on the day: main round, Claim +20 at 21:25 Beijing, Daily X +60 after the day's official post appeared in the evening). The BlockchainAI × Elyon campaign (400 PTS / 6 tasks) was verified on-page as already ENDED on Dec 18 — the reminder's "about 1d 22h left" was wrong; all 6 tasks were closed, 0 credited. Campaign timers are trusted only from the campaign page itself.
- FLOP Dec 19 zero-output day recorded with its mechanism: miner m16 switched models (Qwen3-14B BF16) while the operator script still filtered for the old model — 0 settled, Gn 0, balance 19.002848 → 6.527051 (~12.486 burned in fees, no miner payments). The faucet refill was refused (403): it requires ≥0.425 FLOP of finalized miner spend since the last grant, which one settled session (miner receives 0.51) provides — settle first, then claim. Script fixed to resolve the miner's current model from the catalog; Dec 20 runs settle-first.
- Asentum Day 6 partial: device Chrome dropped mid-run; faucet +5, check-in auto-counted and 6 swaps landed on-chain (nonce 122), while 2 liquidity adds, 5 transfers, AnotherShooter and ASocial 21–25 carried into the Day 7 window (Dec 20, ×1.25 peak day). Streak preserved.
- SimpleChain Day 6 done (~590 PTS est., streak 6); Day 7 streak bonus +150 falls on Dec 20.
- GenLayer: BP 150 converts to GP tonight (2026-12-20 23:59 UTC); the PageFactCheck Projects submission pack was approved on Dec 20 for submission on Dec 21 after the quota reset (demo video skipped — wallet-free verification of claim-1/claim-3 is the fastest judge path). GEN one-time-claim red line unchanged.

## v0.5.7 — 2026-12-18 night (Elyon Dec 18 round completed)
- Elyon's Dec 18 round completed in the evening: 2,070 → 2,290 PTS, rank #10,531 (+220: transfers +45, Claim +20, box +85, tweet +30, comment +20, secret code CONNECTWALLET +20, codes 13/13; Daily X showed "coming soon" all day, so reply B and quote were skipped by rule). Snapshot, conversion and claim announcements remain unpublished; next Claim opens after 21:13 Beijing on Dec 19.

## v0.5.6 — 2026-12-18 evening (GenLayer approval verification)
- Signed-in check on Dec 18 evening verified both PageFactCheck Intelligent Contract submissions APPROVED at 50 pts each (approved Dec 16; Steward reply: "Your Intelligent Contract is accepted. Thank you for contributing."). The BP 50→150 / contributions 3→5 change is exactly the two approvals; the public profile lagged ~2 days. Card updated from "per-submission outcomes not publicly attributable" to the verified approvals, with the profile's unnamed remainder (25 pts / 2 items) still stated as unnamed. BP converts to GP on 2026-12-20 23:59 UTC.

## v0.5.5 — 2026-12-18 (final pre-submission data refresh)
- Elyon TGE-day results recorded: main round +175 to 2,030 PTS / #10,789, evening Claim +20 and secret code EARNPOINTS +20 (codes 12/12) closed at 2,070 PTS / #10,776 (+215 on the day). The TGE check found no on-chain distribution and no open claim; snapshot, conversion and claim announcements remain unpublished as of the Dec 18 morning recheck, scoring is still active, and the Dec 18 round is in progress (first transfer confirmed on-chain, points credit pending verification).
- FLOP Dec 17–18 recorded honestly, including a verified scoring-regime change: Dec 17 settled 0/2 (operator script timeout + miner admission saturation; escrows refunded, 3.03 fees burned, +12 refill); Dec 18 morning settled 1/2 with 15,125 Gn minting just 0.0003025 units. Voucher minting is now aggregateGn × 2e-8 — only real compute counts, escrow size no longer does — and the 7.7 pre-upgrade units face retroactive recalculation to ~0.002 (whether 2e-8 is the final fixed price is unanswered). Route redesigned to escrow 0.6 single-channel multi-turn long inference in the morning window; Dec 18 close balance 19.002848, displayed vouchers 7.7003025, evening experiment 0/2 at zero cost.
- Asentum Day 4–5: XP 2,315.4 / #34,014 → 2,926.07 / #29,974 (5-day streak ×1.10), with X strength scored 100% and Social ×1.1 activated by the Dec 17 test post. The "60M ASE / 6%" pool wording was corrected to unconfirmed-by-official-pages.
- GenLayer: PageFactCheck frontend live-wallet E2E fully passed Dec 17 (read → connect → submit → resolve → readback; claim-3 UNCLEAR 1/2) and the repo/Pages went public. Dec 18 public profile: BP 150 (+100), contributions 5 (+2), rank #898 — recorded with the caveat that per-submission outcomes are not publicly attributable and were not claimed as approvals.
- SimpleChain Day 4–5: 410 PTS / streak 4 → ~500 PTS / streak 5, campaign ACTIVE.

## v0.5.4 — 2026-12-17 (feedback #3: sort by deadline, filter by wallet)
- Responding to tester @duc-34 (Dec 17, on V8; task completed "Yes — smooth"): search narrows instantly and cards already expose cost, effort, category and tasks, but picking what to start today needed two missing controls — a sort by deadline and a filter by required wallet. Changes: (1) new "Sort by deadline" — entries with a dated window come first, soonest first; undated windows follow (by score); ended entries stay last; (2) new wallet filter (EVM / sr25519 identity / Asentum ase1 / no wallet yet) with a per-card wallet chip stating exactly what each entry needs to start (e.g. Elyon: EVM testnet wallet; FLOP: locally generated sr25519 identity; Project Sphere: X-account registration, wallet TBA); (3) every card now carries a deadline chip with days remaining, highlighted when due within 7 days, and the Start-here picks show wallet next to deadline and first step; the copyable action checklist gained deadline + wallet lines. Data: machine-readable `deadlineDate` added where an official date exists (Elyon TGE 2026-12-17; FLOP ~90-day testnet from 2026-11-24 → ≈2027-02-22, marked approximate; SimpleChain 2027-05-10); unpublished windows stay undated rather than guessed.

## v0.5.3 — 2026-12-16 evening (pre-invite accuracy patch)
- Elyon final close corrected to the evening result: 1,855 PTS / rank #11,101 (Claim +20 landed 19:33 JST and a same-day secret-code task EXPLORER +20, codes 11/11; day gain +156). TGE Dec 17 unlocks to the reserve wallet only; snapshot/conversion/claim entry still unpublished; next Claim would open Dec 17 19:33 JST if scoring continues past TGE.
- GenLayer card brought current after the GEN TGE: claim is open but one-time only (claiming now takes the unlocked 20% and forfeits 80%; unclaimed balances auto-enter Pre-Mainnet Staking). Season 1 eligibility live-checked read-only on 2026-12-16 — the Season 2 Builder wallet is NOT ELIGIBLE, recorded plainly: Season 2 completion does not grant Season 1 eligibility. Both contract submissions still PENDING; BP 50 converts Dec 20.
- FLOP Dec 16 outcome recorded: 3/3 settled of 5 opened (2 failures, escrows refunded), vouchers 7.7, balance 5.3797; rounds cut to 2/day from Dec 17 after two net-down days. Fee accounting corrected: actual open fees 1.110–1.160, the 1.3 guardrail was never breached (an earlier 1.41–1.46 figure double-counted a split already inside escrow).
- SimpleChain Day 3 totals added (320 PTS, streak 3); Project Sphere Dec 16 recheck recorded with its X-read limitation stated (official X direct read blocked by HTTP 403, window not directly verified).

## v0.5.2 — 2026-12-16 (data refresh: closing-day verified results)
- Elyon updated to its verified close: final round 2026-12-16 landed at 1,815 PTS / rank #11,134 (Claim +20 due tonight, expected 1,835). Card now documents the verified money path — 80M ELN pool, TGE unlocks 12% (9.6M) to the project reserve wallet first, user distribution unpublished — plus the custody check (838.4M ELN in 7 immutable lockups) and a wallet-separation practice note from live execution (points wallet ≠ receiving wallet, verified by a 0.1 ELN test transfer). Window rewritten as last-call with the snapshot caveat stated plainly.
- Asentum corrected by execution: the IDE deploy +500 previously flagged invite-gated was completed 2026-12-16 via direct IDE deploy with no Console invite (+550 credited at ×1.1; Day 3 XP 1,745.7, rank #38,034). Effort score 4→5 for the now-accessible one-time bonus; ASocial posting route and rotating panel-quest scoring documented.
- FLOP failure day recorded honestly: 2026-12-15 daily run settled 0/3 (miner 503s + RPC disconnect; escrows refunded, ~2.8 FLOP fees burned; faucet down all day, recovered 2026-12-16). Card now warns that automation ≠ stable settlement.
- GenLayer: two Intelligent Contracts submitted 2026-12-14, both PENDING review; milestone gating (Steward-approved project + 14-day wait) documented. SimpleChain: Day-3 streak +50 verified 2026-12-16.

## v0.5.1 — 2026-12-15 (data refresh: day-2 verified results)
- Elyon updated to 1,599 PTS / rank #11,660 after the Dec 15 daily loop; card now documents two measured mechanics — Daily X/quote credit once per official post (no new post, no credit; replies cannot be reused across tasks) and the faucet's rolling 24h cooldown — and notes the Instagram +70 subtask was abandoned after persistent login rate-limiting.
- Asentum updated to Day 2 verified state: 470 XP, rank #60,868, 2-day streak (×1.1 from Day 3), measured daily composition; IDE deploy +500 flagged invite-gated and currently not doable.
- FLOP: daily rounds now running (escrow 2.0 × 3 rounds/day, fee cap 1.3); voucher units equal escrow per round.

## v0.5.0 — 2026-12-15 (feedback #2: start-here path, deadlines, score guide)
- Responding to tester @victoria-2: the scoring rubric was dense before the list, and a score like 70/100 didn't map to a next action. Changes: (1) rubric collapsed into an expandable section so the list comes first; (2) a "Start here — do these first" box ranks the top 3 joinable entries with deadline and first step; (3) every card now shows a deadline chip and a score→action verdict chip (80+ Act now · 65–79 Worth doing · 50–64 Watch · under 50 Skip), with a one-line guide explaining how to read scores.

## v0.4.2 — 2026-12-14 (Elyon verified by full completion)
- Elyon Season 1 upgraded from "official-source scored" to "verified by execution": all 9 tasks completed on 2026-12-14 for 440 pts (on-chain steps independently checked), daily loop documented at 115 pts/day. Card now states the verified point breakdown and that snapshot/conversion remain unpublished ahead of the 2026-12-17 TGE.

## v0.4.1 — 2026-12-14 (FLOP entry verified live)
- FLOP moved from "waiting / not yet" to "live — joinable now": the via-offer entry route was executed end-to-end on 2026-12-14 (0.5 FLOP escrow channel to miner m16, settled paid inference via cooperative close, +10 FLOP faucet refill, first voucher accruing). Card now documents the working route, the ≥0.6 FLOP escrow recommendation and the cooperative-close requirement instead of a blocker.

## v0.4.0 — 2026-12-14 (data refresh: verification queue cleared)
- Re-verified every entry against official sources on 2026-12-14 and shipped the results instead of leaving judges a Dec-4 snapshot:
  - **FLOP** updated from "fully blocked" to the verified half-open state: signed spot offers in the mailbox indexer and miner endpoints with real settlements make the via-offer lane walkable, but ~23% of channels have no service, endpoint escrow minimums run ~3.5 FLOP and settlement success is low; gateway enrollment retired by design, pricing profiles still 0. Score unchanged (82) — the entry route improved, the evidence bar did not move.
  - **Elyon Season 1** added (71): official 80M ELN / 8% pool, planned TGE 2026-12-17, one-time ~470 pts; window scored 5 because the snapshot is unpublished and the TGE date already moved once; backing 4 (unnamed team, no public audit).
  - **GenLayer S2** scored (80), **Asentum S1** scored (62), **SimpleChain** scored (65) — all three left the verification queue with official sources, full steps and honest "Unknown" returns; Asentum's paid staking multipliers are documented as skipped.
  - **Project Sphere** baseline refreshed to 2026-12-13 (still no TGE/contract/claim).
- The "Live — join now" filter now returns 4 genuinely joinable entries instead of an explained empty state, and the empty-state copy was made filter-aware.
- Data version `0.4.0-data-refresh`; embedded offline snapshot regenerated from the same JSON.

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
