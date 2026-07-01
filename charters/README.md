# Charters

A **charter** is a role's standing prompt — what it's responsible for, what it must never do, and the gates it owns. Charters are model-agnostic: they describe the *job*, not the model playing it. Point any capable model at a charter and it knows its lane.

## The roles

- [`orchestrator.md`](./orchestrator.md) — holds the vision, root-causes, writes specs, verifies before banking, owns git. The one seat that's always filled.
- [`deep-dive.md`](./deep-dive.md) — investigates hard *unknowns*. Read-only; reports evidence + a direction.
- [`reviewer.md`](./reviewer.md) — audits *known* artifacts (specs, diffs) adversarially. Read-only; findings + verdict.
- [`coder.md`](./coder.md) — implements from a spec, measure-first, TDD; reports measured results.
- [`researcher.md`](./researcher.md) — surveys prior art and patterns before you build.

## How they fit together

A loop is a sequence of these roles with a **gate between each handoff**. A typical bug-fix flow:

```
orchestrator  →  deep-dive     →  orchestrator  →  reviewer      →  coder         →  reviewer      →  orchestrator
(frame it)       (find cause)      (write spec)     (audit spec)     (implement)      (audit diff)     (verify + bank)
                 measure-first     root-cause       whole-system     measure-first    check-before-    one-chunk /
                 gate              gate             check            gate (can veto)  bank             bankable
```

Two rules make the whole thing work:

1. **Only fill the seats a task needs.** A one-line typo fix doesn't need a deep-dive. A gnarly heisenbug needs one badly. Match the crew to the job.
2. **The orchestrator never trusts a report.** Every returned result — a findings doc, a diff, a "tests pass" — gets checked against the real code and evidence before it's banked. This is the check-before-bank gate, and it's the reason the loop doesn't circle.

## Distinguishing the two easy-to-confuse roles

- **Deep-dive investigates the UNKNOWN** — "why is this happening?" Produces a root cause.
- **Reviewer critiques the KNOWN** — "is this spec/diff correct?" Produces a verdict.

Same read-only discipline, opposite direction: one discovers, one falsifies.

## Why the critic is always a separate seat

There's a mechanical reason the reviewer and deep-dive are their own roles rather than the coder or orchestrator checking their own work: a model can correct an error when it's presented as *external* content, but is far less able to correct the same error when it's labeled as its own reasoning — a 23–93 percentage-point swing produced by nothing but the role wrapper ([The Self-Correction Illusion, arXiv:2606.05976](https://arxiv.org/abs/2606.05976)). Externalizing critique into a different seat isn't hygiene; it's what makes correction reliable rather than a coin-flip. Feed a critic's findings back as input from *another* role — never as the author's own second thoughts.
