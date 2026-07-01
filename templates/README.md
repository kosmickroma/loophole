# Templates

A **template** is a complete loop for a job type — which roles it runs, which gates apply at each handoff, and the prompt shape that drives it. Each is self-contained: you should be able to open one and run it without reading the rest of the repo.

## The library

| Template | Use when | Status |
|----------|----------|--------|
| [`bug-fix-loop.md`](./bug-fix-loop.md) | Something's broken and you want it fixed *correctly* — root-caused, not patched | Seeded from real runs |

More to come as we run them — an audit loop, a research/deep-dive loop, a migration loop. We seed a template from loops that have actually shipped work, not from theory, so the library grows at the pace of real use.

## How to read a template

Every template is built the same way:

- **Use when** — the job shape it fits. Pick the template by the job, not by habit.
- **Crew** — which roles it needs. You fill only the seats the task needs; the template tells you which are optional and when to skip them.
- **The shape** — the sequence of roles with a **gate at each handoff**. The gates are fixed; the crew flexes.
- **Per-step detail** — what each role does and which gate it serves.
- **Trimming** — how to shrink the loop for a small job without dropping the gates that keep it honest.

## The rule that survives every template

Whatever you drop to save time, **keep measure-first and check-before-bank.** Those two are what separate a loop that converges from one that circles. Everything else is negotiable per job.

## Contributing a template

Run a loop on a real job, notice its shape, and write it down the way these are written. A good template is descriptive of something that worked, plus honest about where it's still rough. If you've got a job type these don't cover, that's the most useful thing you can add.
