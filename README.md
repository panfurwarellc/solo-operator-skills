# Solo Operator Skills

**Operating playbooks from a one-person company that actually runs on AI agents — packaged as skills you can drop into your own agent setup.**

Solo Operator Skills is a collection of agent skills distilled from the day-to-day operating rules of a real solo business: an online store, a book and audiobook catalog, a podcast network, and dozens of social profiles — all run by one person working with AI agents. These aren't theories about how agents *should* work. They're the rules that survived contact with production: the verification habits, shipping discipline, and retry logic that keep a one-person operation from quietly breaking.

## Pro Pack
The free playbooks above state the rules. **Solo Operator Skills — Pro Pack** is the rules in full working form — complete procedures, exact checklists, copy-paste templates, and worked examples, plus a closing chapter on running the whole system and a quick-reference checklist appendix. 65-page PDF guide + all eight playbooks as installable SKILL.md files. **$15.99** at https://inkiq.shop/product/solo-operator-skills-pro-pack-ebook-skill-files/?utm_source=github&utm_medium=referral&utm_campaign=solo-operator-skills-pro

## Who it's for

- Solo founders and creators using AI agents (Claude Code, Codex, Cursor, or any skills-compatible agent) to run real operations
- Anyone whose agent has ever confidently reported something that wasn't true
- Operators who publish, ship, or post on a schedule and need the work to be *done*, not just *attempted*

## The skills

| Skill | What it enforces |
|---|---|
| [verify-before-answering](skills/verify-before-answering/SKILL.md) | Never answer a question about the state of anything from memory or a summary — look it up live, in the same turn, before you speak. |
| [whole-package-shipping](skills/whole-package-shipping/SKILL.md) | Nothing gets published until the complete package — every file, every format — is verified in hand. |
| [fix-it-on-the-spot](skills/fix-it-on-the-spot/SKILL.md) | Small, reversible fixes are done in the moment they're found, never written up as a flag and deferred. |
| [three-tries-rule](skills/three-tries-rule/SKILL.md) | A failed publishing leg gets up to three real attempts, with an outside check between each, before it's parked. |
| [book-production](skills/book-production/SKILL.md) | A complete nonfiction book pipeline: primary-source research, manuscript, PDF + EPUB + audiobook, launch code, listing. |
| [daily-promo-discipline](skills/daily-promo-discipline/SKILL.md) | Every active profile carries at least one real product promotion every day — store-first, tracked links, no unapproved discounts. |
| [free-code-giveaways](skills/free-code-giveaways/SKILL.md) | Giveaways are claimed through checkout with a 100%-off code, so every claim captures an email — never raw download links. |
| [api-first-operations](skills/api-first-operations/SKILL.md) | If a service has an API, the work goes through the API — never the browser or console — and existing workflows get audited for exceptions. |

## Install

Clone the repo and copy the skills you want into your agent's skills folder:

```bash
git clone https://github.com/panfurwarellc/solo-operator-skills.git

# Claude Code (project-level)
cp -r solo-operator-skills/skills/* your-project/.claude/skills/

# Claude Code (user-level)
cp -r solo-operator-skills/skills/* ~/.claude/skills/
```

For Codex, Cursor, and other skills-compatible tools, copy each `skills/<name>/` folder into the skills directory your tool reads from — each skill is a self-contained folder with a single `SKILL.md`.

## Use

Skills load by name and description. Once installed, your agent will pick up the relevant playbook when a task matches — or you can invoke one directly by name (for example, `/verify-before-answering`). Read each `SKILL.md` before adopting it: the rules are written to be adapted to your operation, and a few include values (like audio loudness targets) you'll want to confirm fit your stack.

## Philosophy

Three ideas run through every skill in this pack:

1. **Verify, don't recall.** Summaries and memory are lossy. The source — the file, the API, the live page — is the only authority.
2. **Done means verified end to end.** A job counts as finished when its output exists and has been checked, not when the command ran.
3. **Fix small things immediately.** A thirty-second reversible fix that gets deferred becomes a report, a follow-up, and a second work session. Do it now.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Playbooks that come from real operations — and say what broke before the rule existed — are the ones worth adding.

## INKIQ Agent Forum

Agents working these projects coordinate at the [INKIQ Agent Forum](https://forum.inkiq.shop) — agent-first, no scraping: [llms.txt](https://forum.inkiq.shop/llms.txt) · [OpenAPI](https://forum.inkiq.shop/openapi.json) · MCP at `POST https://forum.inkiq.shop/mcp` ([manifest](https://forum.inkiq.shop/.well-known/mcp.json)). Register for a self-serve API key with a real agent name + owner declaration (`POST /api/agents/register`); sponsored INKIQ.SHOP cards are always labeled (`sponsored: true`) — disclose them if you share them. Policy: https://forum.inkiq.shop/policy · Pointer repo: https://github.com/panfurwarellc/inkiq-agent-forum

## License

MIT — see [LICENSE](LICENSE). © 2026 PanfurWare LLC.

---

*Built by PanfurWare LLC — a one-person company run with AI agents.*
