---
name: api-first-operations
description: If a service offers an API for a task, the work goes through the API — never a browser session, admin console, or manual step — and existing workflows are audited regularly for browser steps an API could replace. Use when setting up any integration, automation, or recurring workflow, and when a route breaks.
---

# API-First Operations

## When to use

Choosing how to perform any recurring task against a service: posting, reading stats, managing records, configuring settings. And whenever an existing browser-based or manual workflow breaks — the correct response is to fix or adopt the API route, not to repair the workaround.

## The rules

1. **API if it's there.** Before building any workflow, establish whether the service has an API that covers the task. If it does, that's the route. Browser automation is the fallback for tasks with genuinely no API coverage — and that gap gets written down.
2. **A broken API gets fixed, not bypassed.** When an API route fails (auth, permissions, a bad credential), the work is diagnosing and repairing the API access. Falling back to clicking through a console "just this once" becomes every time, and the API stays broken.
3. **Browser routes are fragile by construction.** They break on redesigns, session expiries, two-factor walls, and location checks. Every browser step in a daily workflow is a scheduled future outage.
4. **Audit on a cadence.** Regularly — daily in a high-volume operation — scan active workflows for steps done through a browser, console, or manual action where a working API exists. Migrate the gap in the same pass: get the key, store it properly, switch the route, verify live.
5. **Credentials live in one proper place.** API keys and tokens go into your credential store the day they're created, named for the service, and are read from there at the point of use — never left only in a settings page, a chat log, or someone's memory.
6. **Verify the new route end to end.** An API route counts as adopted when a real job has run through it successfully — a read-back, a published post, a created record — not when the key merely authenticates.

## The workflow

1. **Inventory.** List the recurring tasks per service and how each is currently performed (API / CLI / browser / manual).
2. **Check coverage.** For every non-API task, confirm from the service's documentation whether an API exists for it.
3. **Migrate the gaps.** Create the key or app, store the credential, rewrite the workflow, run it live once, confirm the output.
4. **Record exceptions.** Tasks with no API coverage stay on the fallback route, documented as known exceptions with the reason — so the next audit doesn't re-litigate them.
5. **Repeat.** New services enter through step 2 by default; the audit keeps the old ones honest.

## Failure modes

- **The console habit.** A daily task runs through a web console because that's how it was first done by hand. Months later the console adds a verification wall and the task silently dies — while an API for the same task existed the whole time.
- **The permanent workaround.** The API's auth breaks; the team routes around it in the browser "temporarily." A year later the workaround *is* the process, and nobody remembers the API route exists.
- **The settings-page key.** A key is generated, used once, and never stored. When it's needed again, the only copy is behind the login that's currently broken.
- **Authenticates ≠ works.** The migration is declared done because the token returns 200 on a profile read — but the write endpoint needed a permission scope nobody requested. The first real job fails in production.
