---
name: three-tries-rule
description: A failed publishing, posting, or delivery leg gets up to three genuine attempts within the same session — with an outside check between attempts to catch silent successes — before it is parked or reported missed. Use whenever an automated step fails once and the temptation is to log it and move on.
---

# The Three-Tries Rule

## When to use

Any repeatable delivery action fails: a social post, an upload, a publish call, a send. Especially work that runs on a schedule, where a one-attempt failure silently becomes a missed day.

## The rules

1. **One failure is information, not a verdict.** Many platform failures are transient: session hiccups, rate windows, a composer that garbled text on the first pass. The first failure tells you something to fix before attempt two — it is not a stopping point.
2. **Three attempts maximum, in the same session.** Park the leg after the third failure and report it missed with the reason. Don't burn the day on one leg, and don't spread attempts across days where the context is lost.
3. **Check from the outside between attempts.** Before retrying, verify whether the previous attempt actually landed despite the error (check the public profile, the platform's own listing, the destination). Tools report failures for posts that succeeded; retrying blind creates duplicates.
4. **Change something between attempts.** Re-authenticate, fix the asset, shorten the text, switch the route. Repeating the identical action three times is one attempt done three times.
5. **The rule overrides job instructions that say "one attempt."** Older playbooks and templates often carry stop-after-one language. This rule supersedes it wherever they conflict.

## The workflow

1. Attempt 1 fails → note the exact error.
2. Diagnose briefly: is it transient, an asset problem, an auth problem, a content problem?
3. Outside check: did it land anyway? If yes, log it as posted and stop.
4. Fix the diagnosed cause → attempt 2. Repeat the outside check.
5. Attempt 3 if needed. If it still fails, park the leg, log the final count and the blocker, and report the miss plainly.

## Failure modes

- **The one-and-done miss.** A daily post fails on a flaky session error, gets logged as "missed," and the account silently skips a day. On retry, the same post routinely lands on attempt two — sometimes the first attempt had even landed already.
- **The blind duplicate.** Attempt 1 timed out but actually published. Without an outside check, attempt 2 posts it again. Now there's a visible duplicate to clean up.
- **The infinite retry.** No cap, no diagnosis, just hammering — until a platform rate-limits or locks the account. Three attempts with changes beats thirty without.
