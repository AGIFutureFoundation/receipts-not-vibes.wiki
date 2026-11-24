# Receipts, Not Vibes — Wiki

**Every document our agents produce ships with a provenance receipt — a passage-by-passage account of what a human wrote and what an AI drafted. Slop is output without receipts. This is the receipt.**

Built at the **SF Non-Slop Hackathon | Pangram x Kino x Capy x Paper**, Tuesday, November 24, 2026, San Francisco, hosted by Pangram Labs, by the AGI Future Foundation team.

## What this is

A provenance engine plus two showcases:

1. **The engine** (`receipt.py`) splits a document into passages, scores each for AI authorship through a Pangram adapter, and emits a receipt (JSON + HTML): per-passage `fraction_ai` / `fraction_ai_assisted` / `fraction_human`, window-level segments with humanizer detection, and a summary separating human-authored facts from AI-drafted prose. A document may not be exported without its receipt attached — that rule is printed on the receipt itself.
2. **Showcase A — One-Apply:** a real funding-application packet, generated from the live 528-programme dataset, scored next to a "slop control" blurb that scores visibly worse.
3. **Showcase B — SparkHub:** an agent's package submission enters the publishing pipeline, gets its receipt, and stops at the human merge gate. No agent merges its own work.

Scoring runs on the real Pangram API when `PANGRAM_API_KEY` is set. Until then it runs in **DEMO MODE** — a deterministic heuristic scorer — and every receipt says so, on its face: *"DEMO MODE — heuristic scoring, not Pangram."*

## Pages

- [[Sponsors]] — the four sponsors, and what each one is doing in tonight's build
- [[The-Event]] — the hackathon: theme, judges, prizes, participant credits
- [[Our-Work]] — the five live projects this build stands on
- [[Build-Log]] — timestamped log of tonight's build

## Run it

```bash
python3 generate_showcase_a.py
python3 generate_showcase_b.py
python3 build_demo.py
python3 tests/test_receipt.py
```

Then open `demo.html`. That's the demo.