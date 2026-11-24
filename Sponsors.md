# Sponsors

Four sponsors, four tools — and every one of them is agent-operable and provenance-friendly. That is not a coincidence; it is the event's thesis expressed in its tool picks. Here is what each sponsor contributes tonight, and what we are using it for.

## Pangram — the detection API inside every receipt

- **What it is:** an AI-content detection API. The Python SDK's `predict(text, model="pangram-4")` returns `fraction_ai`, `fraction_ai_assisted`, and `fraction_human`, plus window-level segments with per-window AI-assistance scores and humanizer detection. A Bulk API scans corpora asynchronously; image/video detection and plagiarism checks round out the surface.
- **What participants get:** $1,000 in Pangram credits.
- **Prize:** $1,000 cash.
- **What we're using it for tonight:** Pangram is the scoring engine of Receipts, Not Vibes — the load-bearing sponsor tool of the lead build. Our receipt engine calls `predict` per passage when `PANGRAM_API_KEY` is set, and the Bulk API is the path to scanning packets at corpus scale. Until the key lands, receipts run in a clearly labelled DEMO MODE (heuristic scoring, never presented as Pangram).

## Kino — the agent-drivable video editor

- **What it is:** a code-first video editor built on Remotion, where edits, motion graphics, and timeline moves are code — so a coding agent and a human edit the same timeline. A local MCP server lets agents search footage and edit projects; imported footage is automatically transcribed, described shot-by-shot, face-detected, and embedded for plain-English search. Founded by Wesley Block and Lucas Igel (Kino's CEO is a judge tonight); YC S23.
- **What participants get:** 2 months of Kino Pro.
- **Prize:** $1,000 cash + 1 year of Kino Pro for the winning team.
- **What we're using it for tonight:** our demo-film toolchain — the surplus-hour build ("Ask Humanity, On Film") cuts real, consented answers in Kino and closes with a Pangram provenance card, with every agent edit visible on the timeline.

## Capy — the coding-agent fleet that ships PRs

- **What it is:** cloud coding agents. A thread spins up an isolated machine (Firecracker microVM), makes the change, opens a pull request, fixes CI and review comments, and merges only when you say so. Captains orchestrate crews of threads in parallel; a REST API starts threads programmatically; a built-in review agent reviews any PR.
- **What participants get:** 1 month of Capy Max ($200 value).
- **Prize:** $1,000 cash.
- **What we're using it for tonight:** the parallel hands. In Showcase B, the submitting agent is a Capy crew member: Capy supplies execution, SparkHub's human merge gate supplies the decision. We don't rebuild either side — Capy's own "merges only on your say-so" model is the same human-gate discipline, and the receipt is what the human reads before saying so.

## Paper — the design canvas that is already code

- **What it is:** a design tool whose canvas is real HTML and CSS — every frame is web markup with true flexbox, so there is no export step between design and shipped page. Paper Desktop runs an MCP server with 24 bidirectional tools: an agent can read the open file, create frames, update styles, and pull a frame's JSX/Tailwind into a repo. Design tokens are CSS variables. Founded by Stephen Haney (co-creator of Radix UI); used by teams at Vercel, Perplexity, and PostHog.
- **What participants get:** Paper Pro free during the hackathon.
- **Prize:** $1,000 cash + 1 year of Paper Pro + swag bags for the winning team.
- **What we're using it for tonight:** the design language of the demo surface. Our demo page is hand-built HTML in Paper's spirit — clean, white, inspectable, already code — and Paper is the first tool we'd reach for to iterate on it visually with an agent in the loop.

---

*Sponsor facts are from the event listing and the sponsors' official sites/docs as retrieved 2026-11-24; see the project README for sources and status.*