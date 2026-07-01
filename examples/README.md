# Examples

Real worked runs of the loops — the method in action, not in theory. Reading a template tells you the shape; reading an example shows you what it feels like when a gate actually fires.

The examples worth capturing here show the gates *doing something a green test run wouldn't*:

- **A deep-dive that flipped a diagnosis** — the frame's hypothesis was wrong, live measurement proved it, and the fix changed direction. (Measure-first gate, working.)
- **A spec that evolved across review rounds** — watch it go from rev 1 to rev 4, each round catching a real blocker: a silent no-op, a safety claim that was already false, a cross-process race. (Check-before-bank, as a spec audit.)
- **A whole-system catch** — a fix that passed its spec and the full suite and *still* broke a coupled invariant, caught only by whole-system reasoning, then encoded as an executable check so it can't recur.

## Status

Scrubbed examples are on the way. The source runs come from real, private codebases, so each one gets generalized — stripped of anything proprietary and abstracted to the underlying pattern — and passes a scrub review before it lands here. A worked example is more useful scrubbed and abstracted anyway: you're here for the *method*, not someone else's business logic.

## Contributing an example

The best examples are honest ones — a run where a gate caught something, or where the loop circled until a gate stopped it. Strip anything private, keep the shape, and show the moment the check mattered.
