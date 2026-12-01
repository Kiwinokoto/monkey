# Agent instructions

This repository is the Reader project. `docs/ROADMAP.md` is the continuity source and must be read before changing code; update it rather than creating parallel handoff files.

## Coordination

- `.agentctl.json` binds this working tree to AgentCtl project `reader` and canonical repo `Kiwinokoto/monkey`.
- Read-only inspection does not require a lease.
- Isolated local edits, tests and commits can continue without AgentCtl or RDC. Prefer the exact `repo:Kiwinokoto/monkey` lease for shared mutation when available. If unavailable, independently verify exclusive ownership and follow the authorized project procedure before publication; defer integration when uncertain. Respect known conflicts and existing leases; never resume a managed mutation after losing its lease. Investigate stale leases before any administrative break.
- AgentCtl is cooperative coordination, not a prerequisite for native Git, tests or independent local work. No new mandatory dependency, transparent command interception or additional restriction without prior explicit approval of impact, failure modes, alternatives and rollback. Preserve native permissions, required CI and branch protection.
- Cloud agents with access to the personal VPS can acquire/release the lease through `/usr/local/bin/agentctl-worker`; never copy its credential into prompts, logs or the repository.
- Before each write, re-check `main`, recent commits and any local/unpushed work when a clone is involved.

## Build and tests

Follow `docs/ROADMAP.md`: TypeScript sources under `src/` are canonical, generated userscript/extension artifacts must stay synchronized, and targeted tests/typecheck/build should pass before publication.
