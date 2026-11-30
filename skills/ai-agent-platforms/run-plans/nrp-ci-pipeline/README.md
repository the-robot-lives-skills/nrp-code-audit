# nrp-ci-pipeline

Executable run plan auditing and repairing a slow, broken, or absent CI pipeline — measured baseline inventory, build/cache fixes validated by before/after timings and quoted cache-hit evidence, smoke-tier PR lane with async full regression, and the house deploy gate (sha-tagged push → CI-bot chart bump → ArgoCD) verified from CI history, ending in a report with a wall-clock budget verdict.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-ci-pipeline ~/.claude/skills/nrp-ci-pipeline
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-ci-pipeline/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
