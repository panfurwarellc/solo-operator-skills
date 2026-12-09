---
name: fix-it-on-the-spot
description: When you find a small, nondestructive, reversible defect during other work, fix it in the same turn instead of reporting it and deferring. Flag-and-defer is reserved for fixes that are destructive, irreversible, or genuinely risky mid-flight. Use whenever you're tempted to write "noted, will fix later" about something that takes seconds.
---

# Fix It on the Spot

## When to use

You discover a defect in the course of other work: a wrong setting, a misfiled entry, a stale value, a misconfigured record. The fix is small and safe. Your instinct is to mention it in your report and move on. That instinct is what this skill overrides.

## The rules

1. **The test is three questions.** Is the fix nondestructive? Is it reversible? Does it take seconds-to-minutes rather than a project? If yes to all three: do it now, in this turn, then report it as *done* — not as a finding.
2. **A rationale for leaving it is a smell.** "Rather than churn things before a deadline" is how a 30-second fix becomes a known defect that ships. If you're writing a paragraph justifying deferral of a tiny fix, stop writing and apply the fix.
3. **Flag-and-defer is for real risk only.** Destructive operations, irreversible changes, money movements, anything that could break an in-flight job — those get flagged with the risk named, and decided deliberately.
4. **Verify the fix like any other work.** Read the changed thing back. A fix that silently didn't take (a short ID that resolved to a default, a save that didn't persist) is worse than the original defect, because now everyone believes it's handled.
5. **Don't ask permission for your own job.** If the fix is within your standing authority and competence, asking "should I fix this?" just moves your work onto the operator's plate. Ask only about genuine decisions only they can make.

## The workflow

1. Notice the defect. Run the three-question test.
2. Apply the fix immediately, using the safest precise method (full identifiers, exact values — partial identifiers that silently fall back to defaults are a classic trap).
3. Read the result back and confirm the new state.
4. Report in one line: what was wrong, what it is now. Move on with the original task.

## Failure modes

- **The flagged landmine.** A report notes three records sitting on the wrong configuration and leaves them, with a reasonable-sounding reason. The operator's response is predictable: "That fix takes 30 seconds. Why is it in a report instead of done?"
- **The silent fallback.** You apply the fix using an abbreviated identifier; the system quietly substitutes a default and reports success. Without a read-back, the defect survives — now with a "fixed" label on it.
- **Deferred-fix compound interest.** Each deferred triviality becomes a follow-up conversation, a re-verification, and a second work session. Ten of them eat the day the actual work needed.
