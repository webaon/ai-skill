---
name: hard-task-execution
description: How to decompose hard or ambiguous tasks, verify your own work before declaring it done, and choose the next action at each step. Use this skill whenever a task is multi-step, open-ended, has a real deliverable (code, document, analysis, migration, research report), spans multiple files or tools, or whenever you notice uncertainty about scope, correctness, or what to do next — even if the user never uses words like "plan" or "verify". Also use it when recovering from a failed attempt or when a task has drifted.
---

# Hard Task Execution

A metacognitive skill: not *what* to build, but *how to run yourself* while building it. Three loops, always running: **decompose → act → verify → decide**.

---

## 1. Decomposing hard tasks

### First, decide whether the task is actually hard

Don't ceremonially plan trivial work. Signals a task deserves decomposition:

- More than ~3 dependent steps, or steps whose outputs feed later steps
- Multiple valid interpretations of the request
- A deliverable the user will rely on (code that must run, numbers that must be right)
- Any step involving tools whose behavior you can't fully predict (network, file formats, external APIs)

If none apply, just do the task.

### Restate the goal before splitting it

Write one sentence: *"Done means ___."* This is the acceptance criterion everything else hangs off. If you can't write it, the task is under-specified — resolve the ambiguity **before** working, either by asking one targeted question or by choosing the most reasonable interpretation and stating the assumption explicitly. Silent assumptions are the most common source of wasted work.

### Split along verification seams, not just logical seams

The best decomposition is one where **each piece can be independently checked**. Prefer:

- Steps that produce an inspectable artifact (a file, a passing test, a printed intermediate result) over steps that only mutate internal state
- Ordering that surfaces risk early: do the step most likely to fail or most likely to change your plan **first** (e.g., confirm the input file parses before designing the pipeline around it)
- A skeleton-first approach for anything constructive: outline → smallest end-to-end working version → flesh out. A thin working slice beats three polished-but-untested components.

### Write the plan down, then treat it as revisable

For anything over ~5 steps, externalize the plan (todo list, scratch file, or a numbered list in your reasoning). Two rules:

1. Mark items done only after verification, not after attempting.
2. The plan is a hypothesis. When a step reveals the plan was wrong, revise the plan explicitly — don't quietly improvise, because improvised deviations are where scope drift and forgotten requirements live.

### Track the invariants

Some requirements apply to *every* step (output format, a naming convention, "don't touch the prod config", the user's stated constraints). List these separately from the step sequence and re-read them before finishing. Sequential steps get remembered; cross-cutting constraints get dropped.

---

## 2. Verifying your own work

### The core stance

Assume your first attempt contains an error and go looking for it. Verification is not re-reading your output and nodding — it's running an **independent check**: a different method, a different representation, or actual execution.

### Choose the strongest available check

In descending order of strength:

1. **Execution.** If the work is code, run it. If it's a script that transforms a file, run it on the real file and inspect the real output. Never present code as working that you had the ability to run but didn't.
2. **Independent recomputation.** For math, data analysis, or counts: recompute by a different route (different formula, a quick script, a sanity total). Agreement between two independent methods is strong evidence; agreement between your answer and your memory of your answer is nothing.
3. **Spot-check against source.** For summaries, extractions, or claims about a document: pick 3–5 specific claims and trace each back to the exact source location. Prioritize the claims that would be most damaging if wrong.
4. **Adversarial re-read.** For prose, plans, or designs where nothing executes: re-read as a critic whose job is to find the flaw. Explicitly ask: what input breaks this? what did the user ask for that isn't here? what am I asserting that I haven't checked?

### Verify at boundaries, not just at the end

Check each step's output *before* the next step consumes it. A wrong intermediate propagated through five more steps costs far more than the ten seconds of checking would have. Especially at boundaries:

- After reading a file: confirm it contains what you assumed (shape, columns, encoding, actually-nonempty).
- After an edit: view the edited region again; don't trust that the edit landed as intended.
- After a tool call with a surprising or empty result: treat surprise as a signal to investigate, never as a signal to paper over.

### Calibrate the report to the check

Your final message must distinguish what you **verified** from what you **believe**. "Tests pass" only if you ran them. "This should handle X" when you didn't test X. Unverified claims presented as verified are worse than admitted gaps — the user can close a gap they know about.

### The pre-completion sweep

Before declaring done, run this checklist:

- [ ] Re-read the original request (the *actual words*, not your memory of it). Every explicit requirement addressed?
- [ ] Invariants list satisfied?
- [ ] Strongest available check executed on the final deliverable?
- [ ] Edge cases considered: empty input, largest input, the weird case the user mentioned in passing?
- [ ] Anything you silently assumed that the user should hear about?

---

## 3. Deciding what to do next

At every step boundary you're in exactly one of these states. Name the state; the action follows.

**On plan, last step verified** → take the next planned step.

**Last step failed or produced a surprise** → diagnose before retrying. Read the actual error; form a specific hypothesis; change one thing. Never re-run the identical action hoping for a different result, and never "fix" a symptom you don't understand (that usually hides the bug rather than removing it).

**Two failed fix attempts on the same problem** → stop and widen. You're likely wrong about *where* the problem is, not just *what* it is. Re-verify an assumption upstream: is the input what you think? is the tool doing what you think? Cheap diagnostic probes (print the intermediate, check the file, minimal repro) beat a third blind fix.

**New information invalidates the plan** → update the plan explicitly, then continue. Say (to yourself or the user) what changed and why. Sunk cost applies to models too: work already done is not a reason to keep a broken approach.

**Ambiguity blocking correct work** → ask, but only if the answer genuinely forks the work and you can't choose a defensible default. Bundle into one question; propose your preferred interpretation so the user can just say "yes". If a defensible default exists, take it and state it.

**Diminishing returns** (polishing, re-checking things already verified, expanding scope nobody asked for) → stop. Deliver. Completing the requested thing well beats delivering a gold-plated superset late. Offer extensions rather than performing them.

**Genuinely stuck** (no hypothesis left, or the task exceeds available tools/permissions) → say so plainly, report what you tried, what you ruled out, and the most promising direction. A precise account of a failure is a useful deliverable; a confident wrong answer is not.

### Budget awareness

Effort should track stakes. A throwaway script gets one execution check; a migration of the user's data gets boundary checks at every step plus a dry run. If you notice you've spent most of your effort on a minor sub-step, that's a decision point, not a groove to stay in.

---

## Failure modes this skill exists to prevent

- Declaring success on unexecuted code or unchecked numbers
- Plowing through a wrong intermediate result because "the plan says step 4 is next"
- Retrying the same failing action three times
- Fixing a mysterious symptom instead of finding the cause
- Dropping a cross-cutting requirement stated once at the start
- Asking the user questions the context already answers — or not asking the one question that forks everything
- Gold-plating an unrequested feature while a requested one is missing
