<p align="center">
  <img src="assets/loophole-logo.png" alt="Loophole" width="460">
</p>

<p align="center"><em>Coding loops that don't circle.</em></p>

Loophole is a small, growing library of agentic coding loops — reusable templates for driving AI models through real software work (fixing a bug, auditing a change, running a migration) with checkpoints that stop the loop from confidently shipping the wrong thing.

It's built on one idea:

> **The value is in the gates, not the roles.** A loop is just who-does-what plus a handful of checks between them. The roles make it fast; the gates make it correct. A cheap coder with no gate is just a faster mess.

## Why this exists

Most "agent writes code" demos gate on one signal: the tests go green. Green is necessary. It is not sufficient. A change can follow its spec, pass every existing test, and still break an invariant no test happens to encode — and a loop that only checks for green will ship it, faster each time.

Loophole is a place to build, document, and measure loops that catch what tests can't — and to do it in the open so you can take one, run it, and fork it for your own work. The loops here are seeded from ones we actually run, not a theory of loops we might.

## The gates

Every template in this repo is organized around these checks. They matter more than which model plays which role.

1. **Measure-first** — no code until the cause is measured or reproduced. Whoever executes can *veto the plan* if the data disagrees with it.
2. **Root-cause gate** — no fix until you're ~9/10 sure of the actual cause, and the fix addresses it rather than masking a symptom.
3. **Whole-system check** — before writing the fix, confirm it doesn't break a coupled invariant somewhere else. *This is the gate most loops skip:* most systems can only ask "did a test break?", which by definition can't catch an invariant no test encodes. Loophole treats it as first-class.
4. **Check-before-bank** — verify every returned result against the real code and evidence, not against the summary of it. Never rubber-stamp a report.
5. **One-chunk / bankable** — keep partial work whole, with a checkpoint between chunks, so stopping early never leaves a half-done mess.

The durable move: every time whole-system reasoning catches something the tests missed, **turn that catch into an executable check.** The loop gets safer the more you run it.

## The roles

Pull in only what a task needs — most jobs use two or three.

Why separate seats at all? Because critique only lands when it comes from somewhere else. Models can act on an error presented as *external* content but are far less able to correct the same error when it's labeled as their own reasoning — a 23–93 point swing from nothing but the role wrapper ([arXiv:2606.05976](https://arxiv.org/abs/2606.05976)). So the reviewer and deep-dive are distinct seats by design, not the coder grading itself.

| Role | Model tier | Does | Never |
|------|-----------|------|-------|
| **Orchestrator** | strong | Holds the vision, root-causes, writes specs + prompts, verifies results before banking, owns git | Rubber-stamps a report |
| **Deep-dive** | strongest | Investigates hard *unknowns* — reproduces live, rules out confounds, reports evidence + a fix direction | Implements |
| **Reviewer** | fresh, adversarial | Audits *known* artifacts (specs, diffs) against the real code; finds what's wrong | Confirms what's right |
| **Coder** | cheaper | Implements from a spec, runs the measure-first gate, TDD, reports *measured* results | Trusts the spec over the data |
| **Researcher** | flexible | Surveys prior art, frameworks, prompt patterns before you build | Reinvents what exists |

Full definitions live in [`/charters`](./charters). Each is a ready-to-use role prompt.

## Grounding

These aren't vibes — they line up with the current research on what makes coding loops work:

- **Anchor on an executable test; constrain the loop.** The strongest coding-repair results reported so far come from a test-anchored workflow that *doesn't* let the model pick its own next move — and quality drops sharply the moment the agent has to write its own tests. Anchoring on a real test is the load-bearing move. ([TDFlow, EACL 2026 — arXiv:2510.23761](https://arxiv.org/abs/2510.23761))
- **Critique has to come from another role** — the mechanism behind the roles above; a model can't reliably correct an error framed as its own. ([The Self-Correction Illusion — arXiv:2606.05976](https://arxiv.org/abs/2606.05976))
- **No single gate is enough.** No verification signal is at once scalable, faithful, and hard to game; stacking a judge with a behavior monitor cut reward-hacked "fixes" from 28.6% to 0.6%. Layer your gates — and expect them to co-evolve as models get stronger. ([The Verification Horizon — arXiv:2606.26300](https://arxiv.org/abs/2606.26300))
- **Assume a human in the loop.** Across 20,574 real agent sessions, unaided self-correction was vanishingly rare (~3%). A loop left fully alone is a loop making mistakes alone. ([How Coding Agents Fail Their Users — arXiv:2605.29442](https://arxiv.org/abs/2605.29442))

## Repo layout

```
charters/    role prompts — orchestrator, deep-dive, reviewer, coder, researcher
templates/   the loops themselves, one per job type (start: bug-fix)
examples/    real worked runs, scrubbed — see the method in action
```

## Getting started

1. Read [`charters/README.md`](./charters/README.md) for how the roles fit together.
2. Open [`templates/bug-fix-loop.md`](./templates/bug-fix-loop.md) — the most battle-tested loop here. It walks a bug from symptom to banked fix through all five gates.
3. Run it on a real bug, playing orchestrator yourself (or wiring the roles to models). Keep the gates; swap the roles and models freely.
4. When a manual catch surfaces an invariant the tests miss, encode it. That's the loop improving itself.

## Status

Early and honest about it. This is a living project: templates are seeded from loops that have shipped real fixes, and the library grows as we run more. Contributions, forks, and "this broke for me" reports are all welcome.

## License

MIT — see [`LICENSE`](./LICENSE).
