# nrp-branch-consolidation

Executable run plan sweeping a repo — or fleet-wide, every checked-out submodule of the trl-infra monorepo — for branches not merged into the base branch, classifying each with evidence (landed-elsewhere via git cherry, stale fleet-gitlink, active/keep), then deleting approved drop candidates (each recorded with its tip sha) and landing keepers via PR, ending with a reconciliation and consolidation report.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-branch-consolidation ~/.claude/skills/nrp-branch-consolidation
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-branch-consolidation/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
