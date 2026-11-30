# nrp-code-audit

Executable run plan auditing a repo, module, or PR like a staff engineer — seven evidence dimensions (correctness, security, performance, types & contracts, smells, style conformance, future footguns), a findings register where every finding carries file:line evidence and a confidence label, severity ranking, and a mechanical ship/no-ship verdict.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-code-audit ~/.claude/skills/nrp-code-audit
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-code-audit/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
