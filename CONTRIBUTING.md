# Contributing to Solo Operator Skills

Thanks for your interest. This repo collects operating playbooks for people who run real businesses with AI agents. The bar for a useful contribution is simple: **the rule has to come from something that actually broke, cost money, or cost time** — and the skill has to say what happens if you don't follow it.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` — one folder per skill, kebab-case name.
2. Use the same frontmatter as the existing skills:

   ```markdown
   ---
   name: your-skill-name
   description: One or two sentences. Say what the skill enforces and when an agent should reach for it — this text is what agents match on.
   ---
   ```

3. Structure the body like the existing skills:
   - **When to use** — the situations that should trigger the playbook
   - **The rules** — the non-negotiables, stated as direct instructions
   - **The workflow** — the steps, in order
   - **Failure modes** — what going wrong looks like, and what it costs

4. Write in original, generic wording. No company-specific data, no account handles, no internal tool names, no credentials, no customer information — a skill should be adoptable by any solo operator as-is.

## Improving an existing skill

- Tighten wording, add a failure mode you've hit in your own operation, or adapt a value (a threshold, a target, a cap) with a note on why your number works better.
- Keep the rule's intent intact. If you think a rule is wrong, open an issue and make the case from experience.

## Pull requests

- One skill (or one fix) per PR.
- In the PR description, say where the rule comes from: what broke, what it cost, what changed after the rule existed. That story is the documentation.
- By contributing, you agree your contribution is licensed under the repo's MIT license.
