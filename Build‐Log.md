# Build Log — Receipts, Not Vibes

*All times Pacific, Tuesday Nov 24, 2026. Entries record what was actually done and verified; anything not yet done says so.*

## Before the event

- **~09:45** — Event identified from the Luma listing (SF Non-Slop Hackathon | Pangram x Kino x Capy x Paper, tonight 5:00–10:00 PM, hosted by Pangram Labs). Founder joined the waitlist — event full, host approval pending. Waitlist submission carried Founders One-Apply as the creative project and the slop-gate idea.
- **~10:00** — Sponsor research completed (`TOOLS_AND_IDEAS.md` in the hackathon folder): the four tools documented from their official sites/docs (Pangram detection API + Bulk API; Kino's MCP-driven Remotion editor; Capy's thread→PR crews; Paper's HTML/CSS canvas + 24-tool MCP), compared against our stack, and three ideas sized to the 5-hour window and ranked. **Idea 1 — "Receipts, Not Vibes" — selected as the lead**, with a dual build: One-Apply receipts (Showcase A) + the SparkHub merge gate (Showcase B).
- **~10:03** — Sponsor account signups started (Pangram, Kino, Capy, Paper) under the Foundation email, so the participant credits ($1,000 Pangram credits, 2 months Kino Pro, 1 month Capy Max, Paper Pro during the event) have somewhere to land. Signups that require the founder to set a password stop at that step for him — agents never set passwords.

## The build

- **10:04** — Project tree created: `receipts-not-vibes/` (engine, samples, showcases, tests, wiki).
- **10:04** — `receipt.py` written: passage splitting, window segmentation, the Pangram adapter (`predict`, model `pangram-4`, live only when `PANGRAM_API_KEY` is set), the deterministic DEMO MODE heuristic scorer, receipt JSON, and the HTML renderer. The DEMO MODE label is emitted by the engine itself — it cannot be forgotten by a caller.
- **10:05** — Slop control written (`samples/slop_control.txt`): a generic AI grant blurb, deliberately saturated with the genre's tells, as the demo's control sample.
- **10:05** — `generate_showcase_a.py` written and run: a real One-Apply packet generated from `one-apply-data-v3.json` (Transformative AI Fund record, Foundation profile, the page's own packet layout) and scored. **Demo-mode result: 15% AI / 3% AI-assisted / 82% human.** Slop control scored alongside: **100% AI / 0% human.**
- **10:05** — `generate_showcase_b.py` written and run: an agent package submission (Capy crew member) enters the simulated SparkHub pipeline; receipt attached (**34% AI / 8% assisted / 58% human** — the submission deliberately includes one slop paragraph, and the receipt catches it); gate record written as **BLOCKED — awaiting human decision**, by design.
- **10:05** — Tests written and run: **7/7 pass** in DEMO MODE (receipts produced end-to-end for both samples; demo label present in JSON and HTML; fractions sum to 1.0; summary buckets partition the passages; slop scores strictly worse than the real packet; gate record blocked with receipt attached; export rule present). Output recorded in `TEST_RESULTS.txt`.
- **10:06** — `build_demo.py` run: `demo.html` (single self-contained page, ~29 KB, no external assets) generated from the actual receipt JSONs — both showcases, the live-flippable merge gate, the 60-second demo script, sponsors, and our work. DEMO MODE labelling appears on the page banner and inside every embedded receipt.
- **10:07** — README and wiki written (Home, Sponsors, The-Event, Our-Work, this log). Tree is git-ready; pushing rides the founder's own GitHub session (the agent has no GitHub login of its own).

## Still open at the time of writing

- **Pangram API key** — the sponsor account signup was in progress; when the key lands, set `PANGRAM_API_KEY`, `pip install pangram-sdk`, and re-run the generators + demo builder to re-score everything live. Receipts will then read "Pangram API (live)".
- **Waitlist** — the founder's spot is pending host approval; the approval notice goes to the Foundation Gmail.
- **GitHub** — repo creation/push happens from the founder's signed-in session; this tree (including `wiki/`) is ready to push or paste as-is.