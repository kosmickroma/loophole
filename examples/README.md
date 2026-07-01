# Examples

Real worked runs of the loops — the method in action, not in theory. Reading a template tells you the shape; reading an example shows you what it feels like when a gate actually fires.

The examples worth capturing here show the gates *doing something a green test run wouldn't*:

- **A deep-dive that flipped a diagnosis** — the frame's hypothesis was wrong, live measurement proved it, and the fix changed direction. (Measure-first gate, working.)
- **A spec that evolved across review rounds** — watch it go from rev 1 to rev 4, each round catching a real blocker: a silent no-op, a safety claim that was already false, a cross-process race. (Check-before-bank, as a spec audit.)
- **A whole-system catch** — a fix that passed its spec and the full suite and *still* broke a coupled invariant, caught only by whole-system reasoning, then encoded as an executable check so it can't recur.

## Examples in the wild

While our own scrubbed worked-runs are in progress, these open-source projects are good places to see the patterns Loophole is built on, running in real code. (Activity is noted per entry; all links verified mid-2026.)

- **[mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent)** (MIT) — a ~100-line agent that fixes GitHub issues. The clearest possible reference for a minimal reproduce→fix loop.
- **[OpenHands](https://github.com/All-Hands-AI/OpenHands)** (MIT) — a self-hosted control center for coding agents; plan/execute plus generate-test-repair with multiple tool gates.
- **[opencode](https://github.com/sst/opencode)** (MIT) — a provider-agnostic terminal agent; a good example of routing different models to different roles.
- **[aider](https://github.com/Aider-AI/aider)** (Apache-2.0) — terminal pair-programming with a real git workflow and an opt-in test-run gate (`--auto-test` / `--test-cmd`).
- **[SWE-agent](https://github.com/SWE-agent/SWE-agent)** (MIT) — the agent-computer-interface work; reproduce-before-fix mediated by tool gates.
- **[moatless-tools](https://github.com/aorwall/moatless-tools)** (MIT) — hierarchical search/edit over large repos. *(Quieter since late 2025 — study it for the pattern.)*

Two frozen-but-foundational references — read them for the *idea*, not as maintained tools:

- **[Agentless](https://github.com/OpenAutoCoder/Agentless)** (MIT) — the canonical fixed-workflow, "the-LLM-doesn't-choose-its-next-action" pattern (localize → repair → validate). Unmaintained since late 2024.
- **[AlphaCodium](https://github.com/Codium-ai/AlphaCodium)** (AGPL-3.0) — the canonical flow-engineering / test-based iterative loop. A frozen research artifact; note the copyleft license.

## Status

Scrubbed examples are on the way. The source runs come from real, private codebases, so each one gets generalized — stripped of anything proprietary and abstracted to the underlying pattern — and passes a scrub review before it lands here. A worked example is more useful scrubbed and abstracted anyway: you're here for the *method*, not someone else's business logic.

## Contributing an example

The best examples are honest ones — a run where a gate caught something, or where the loop circled until a gate stopped it. Strip anything private, keep the shape, and show the moment the check mattered.
