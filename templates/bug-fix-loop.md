# Loop — Bug fix

**Use when:** something is broken and you want it fixed *correctly* — root-caused, not patched-over — with a diff you can trust in main.

**Crew:** orchestrator (always), + deep-dive *if the cause is unknown*, + reviewer, + coder. Skip the deep-dive for a bug whose cause you can see by reading; never skip it for a heisenbug.

**The shape:**

```
1. FRAME      orchestrator   →  reproduce the symptom, state the hypothesis
2. FIND       deep-dive      →  measure the cause, rule out confounds        [GATE: measure-first]
3. CONFIRM    orchestrator   →  ~9/10 on the cause? non-bandaid?             [GATE: root-cause]
4. SPEC       orchestrator   →  write the fix spec + whole-system check      [GATE: whole-system]
5. AUDIT      reviewer       →  audit the spec against the code
6. BUILD      coder          →  measure-first, then TDD the fix              [GATE: measure-first, can veto]
7. AUDIT      reviewer       →  audit the diff against the spec
8. BANK       orchestrator   →  verify against reality, commit              [GATE: check-before-bank]
```

Each step is a checkpoint. If a gate fails, you loop back — you don't push forward. That's the whole point.

---

## 1. Frame (orchestrator)

Before anyone touches anything:

- **Reproduce the symptom.** If you can't make it happen, you can't know when it's fixed. A bug you can't reproduce goes straight to the deep-dive. Note that a reproduction is really *a test you can run* — and if one doesn't exist yet, writing that failing test is the first real work of the fix, not a formality. (Anchoring a repair loop on a real, runnable test drives the strongest reported repair results; quality drops sharply when the agent has to invent its own — test generation is the current bottleneck. [TDFlow, arXiv:2510.23761](https://arxiv.org/abs/2510.23761).)
- **State the hypothesis explicitly** — and hold it loosely. "I think X is causing Y." Writing it down is what lets a later measurement *falsify* it.
- **Decide the crew.** Cause obvious from reading? You may not need a deep-dive. Cause murky, intermittent, or surprising? You do.

## 2. Find the cause (deep-dive) — GATE: measure-first

Only if the cause is a genuine unknown. Hand the deep-dive a self-contained question and "report, don't implement."

**The gate: no code until the cause is measured or reproduced.** The deep-dive:

- Reproduces the failure live, under controlled conditions.
- **Rules out confounds one at a time** — input size, memory, caching, ordering, environment. Show the suspected variable is the one that actually moves the outcome.
- Reports a table of trials (including the runs that *didn't* fail — the contrast is what isolates the cause), the mechanical link from cause to symptom, external corroboration if it's a known issue, and a fix *direction* (not a patch).

**This gate can flip your diagnosis.** If the measurement contradicts the frame's hypothesis, the measurement wins. That's a good outcome.

## 3. Confirm the cause (orchestrator) — GATE: root-cause

- **Are you ~9/10 on the cause?** Not "this is plausible" — "the evidence points here and I've seen the alternatives ruled out." If you're at 6/10, you're not done investigating.
- **Is the fix non-bandaid?** Does it address the actual cause, or mask a symptom? A retry around a call that shouldn't be failing is a bandaid; removing what makes it fail is a fix.

Don't pass this gate on confidence alone — pass it on evidence you've checked yourself.

## 4. Write the spec (orchestrator) — GATE: whole-system

The spec is the contract the coder builds from. It must include:

- **Root cause (proven)** — one or two sentences, with the confidence level and what backs it.
- **The fix** — specific: files, the change, what to keep and why.
- **Measure-first gate for the coder** — a hypothesis the coder is *expected to verify and can veto*. State the pass/fail threshold ("≥10 real calls conform → ship; any drift → STOP and report").
- **Whole-system check** — *before* you finalize: does this change break a coupled invariant?

  > The trap that motivates this gate: a fix that passes its spec, passes the full suite, and still violates a system-wide guarantee no test encodes — e.g. adding one retry to a call quietly changes the turn's worst-case time budget from `work + 1×call` to `work + 2×call`, blowing a wall-clock ceiling the invariant test didn't check. Only whole-system reasoning catches it. **When you catch one, encode it as an executable check** (assert `work + MAX_ATTEMPTS × call < ceiling`, sharing the *same constant* the retry loop uses) so adding a retry breaks the test automatically. The loop gets safer the more you run it.

- **Don't-touch list** — what's out of scope and verified independent.
- **Tests** — named explicitly, including the coupled-invariant check above.

## 5. Audit the spec (reviewer)

Fresh, adversarial eyes on the plan *before* code is written — cheap to fix here, expensive later.

- Verify the spec's code claims by **reading the files** ("it says validation already runs on this output — does it?").
- Hunt the cross-effect the spec missed. Stress the scope. Flag a simpler path if one exists.
- Verdict: **ship** / **fix-first** / **rethink**. Loop back to step 4 on anything but ship.

*(Real specs take more than one round. A three-round audit that catches a silent no-op, a false "stays fast" claim, and a cross-process race is three blockers a green test run would never have shown. Rounds are the method working, not the method failing.)*

## 6. Build the fix (coder) — GATE: measure-first, can veto

Hand the coder the spec as the contract: "read `<spec>` first."

- **Run the measure-first gate.** Measure the spec's hypothesis before implementing. **If the data disagrees, STOP and report** — don't build a wrong spec. The veto is a feature.
- **TDD** — write the failing test, watch it go RED for the right reason, then GREEN. Include the coupled-invariant test from the spec.
- Report **measured results**: conformance rate, before/after numbers, RED→GREEN, full-suite counts. Not "done" — numbers.

## 7. Audit the diff (reviewer)

- Does the diff do what the spec said? Verify the coder's claims against the actual diff — **read it**, don't trust the report.
- Do the tests test the real thing? Was RED real? Does the coupled invariant actually assert what it should?
- Any new cross-effect the change introduced? Verdict again: ship / fix-first / rethink.

## 8. Bank it (orchestrator) — GATE: check-before-bank

The last gate, and the one that defines this method:

- **Verify every result against reality, not the summary.** Read the diff yourself. Re-run the full suite yourself. Re-read the trial table. A "tests pass" is a claim until you've watched them pass.
- **Confirm the whole-system invariant is now encoded**, not just reasoned about.
- **File the backlog notes** the coder surfaced (out-of-scope findings) so they're not lost.
- Then, and only then: branch → commit → merge. **Keep it bankable** — the commit is whole, the suite is green, nothing is half-done.

---

## Trimming the loop

- **Trivial, obvious-cause bug:** orchestrator → coder → orchestrator-verifies. Keep measure-first and check-before-bank; drop the deep-dive and maybe the separate reviewer.
- **Gnarly heisenbug:** the full crew, and expect the deep-dive and the spec-audit to each take multiple rounds. This is where the loop earns its cost.

The gates are fixed. The crew flexes to fit the bug.
