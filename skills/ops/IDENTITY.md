# reverse-skill identity (comparison with Z3r0)

> This document defines **what this package is**. reverse-skill uses ideas from Z3r0 for evidence, scope, roles, and timelines. It is **not** a Z3r0 platform.

## What this package is

| Aspect | reverse-skill |
|------|----------------|
| Package type | **Skill router package** with methods and tool bootstrap for any AI client (Claude/Cursor/Codex…) |
| Entry point | `RULES.md` → `MASTER-ROUTING` / `master-route.ps1` → specialist skill |
| Tool information | `tool-index.md` and `bootstrap-manifest.json`. Use the actual local paths. Do not guess. |
| Lessons learned | Anonymized entries in `field-journal/` |
| Outputs | Markdown reports and a local `work/<case>/` directory that Git ignores |
| Deployment | Use `git clone`. No required PG, UI, or Docker pool. |

## What this package does not provide

| Z3r0 feature | reverse-skill **omits by design** |
|---------|---------------------------|
| React operations console | ❌ |
| FastAPI control plane and WebSocket sessions | ❌ |
| PostgreSQL evidence store | ❌ |
| LightRAG service | ❌ |
| Docker host pool and noVNC control proxy | ❌ (The **documentation** can recommend an optional sandbox profile.) |
| Multi-Agent process runtime | ❌ (Provides only a **role-to-skill map and a handoff protocol**.) |

## How this package uses ideas from Z3r0

| Concept | reverse-skill implementation |
|------|-------------------|
| Authorization and project boundaries | `ops/scope-contract.md` → `scope.md` for each case |
| Evidence→Finding→Path | `ops/evidence-finding-path.md` and report templates |
| Specialist roles | `ops/role-map.md` (Lead/cie/cpe/cre…→ skill) |
| Replay | Append entries to `work/<case>/timeline.md` |
| WorkItem/coverage | `workitems.md` and coverage checkboxes |
| Sandbox tool coverage | Compare `ops/sandbox-profile.md` with bootstrap-manifest |
| Outbound network control | `network_profile` field (offline/lab/authorized) |

## Features to keep

1. **Three-axis routing and PRIMARY fast path** (target type, intent, and toolchain)
2. **On-demand tool bootstrap** for Windows/Kali/Linux/macOS
3. **MCP support** (IDA/Burp/jshook/anything-analyzer)
4. **Anonymized lessons in field-journal**
5. **Instruction adherence**: ACTION REQUIRED, completion checks, and no premature stops

## Relationship with Z3r0

```text
Z3r0 = Red team operating system and team collaboration platform
reverse-skill = Security task router and instructions for an Agent

Possible future option: Add the package's skills to Z3r0 sandbox-local skills.
Current state: The package works without a Z3r0 installation.
```

## Relationship with the 800+ community micro-skills

- **Do not** add a large skill library as a submodule. It increases the risk of poisoning and the maintenance cost. See `skill-supply-chain.md`.
- **Maintain** `references/community-security-skills.md` as an index and a guide for using references.
- **Use** `domain-coverage-map.md` to show why routing to detailed skills is more useful than collecting many small skills.
- For external skill installation, apply AST10 guidance. Trust only curated sources, such as Trail of Bits curated.
