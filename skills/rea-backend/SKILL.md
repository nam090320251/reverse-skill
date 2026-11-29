---
name: rea-backend
description: Optional REA (morluto/rea) MCP backend for authorized native, Electron, and APK reverse engineering. Use only when REA MCP tools are registered.
---

# REA optional backend

Use REA as a tool provider when its MCP tools are registered and a reverse target (native binary, Electron app, or Android APK) is in scope. REA never replaces reverse-skill routing: `skills/config/routing.json` still picks the PRIMARY skill, and this skill only supplies REA tools to that skill when they are available.

## Start safely

1. Confirm the repository case scope is ready (`work/<case>/scope.md`, `auth.status=granted`) before acting on any target.
2. Check `skills/tool-index.md` for the `rea` capability. REA is optional; if it is not registered, do not block the task — fall back to the PRIMARY skill below.
3. Obtain REA only from its official source (`morluto/rea` on GitHub, `rea-agents` on npm, `rea.tools`). Copied READMEs or mirrors are not authoritative. Commercial native providers (IDA, Hopper, JEB) must be obtained and licensed legally and separately.
4. Run `npx rea-agents setup` from a trusted directory outside the analyzed project. REA runs locally.
5. Work on copies of targets. Record file hashes, imports, exports, and entry points before promoting any finding.

## Check for REA tools

REA is a tool provider, not a route. Detect it before preferring it:

1. If the MCP tool `binary_session` is registered, call it with `{}` and read `result.tool_availability` to see which engines and target families are ready.
2. Or run the read-only readiness probe:

```text
npx -y rea-agents@latest doctor --json
```

   Add `--provider ghidra|hopper|ida|jadx|kuna`, `--client codex|claude_code`, or `--skill` to scope the check.

If neither the MCP tools nor the CLI are present, REA is unavailable — use the fallback skill and stop here.

## Set up REA (only when missing and the user approves)

Setup writes client-global MCP configuration, so it is opt-in and must be disclosed before running:

```text
npx rea-agents@latest setup
```

- Run it from a trusted directory outside the analyzed project.
- It previews changes, requires approval, backs up the existing config, and writes an `mcpServers.rea` entry that launches `npx -y rea-agents@<version> mcp`.
- Restart the agent/client afterward so the `rea` MCP server is registered.

Register the REA MCP server only in the MCP client the user selected. The reviewed source is [`morluto/rea`](https://github.com/morluto/rea), MIT-licensed, npm package `rea-agents`, MCP Registry id `io.github.morluto/rea`. It is not an official component of any disassembler vendor. This skill was checked against `rea-agents` 6.10.1 on 2026-11-29. Pin the reviewed version rather than an unbounded package:

```text
npx -y rea-agents@6.10.1 mcp
```

## Choose the target family

REA exposes tool families per target. Pick the family that matches the scoped target; discover the live tool list instead of assuming every upstream tool is present.

- **Native binary** (ELF/PE/Mach-O, firmware images): open with `open_binary`, then `list_procedures`, `search_procedures`, `list_strings`, `analyze_function`, `compare_functions`, `xrefs`, `build_call_path`, `trace_feature`, and `inspect_native_instruction`. Deep native decompilation needs a provider (Hopper/Ghidra/IDA/Kuna) reported ready by `tool_availability`.
- **Electron app**: use the electron/javascript-runtime families plus `inspect_artifact` and `capture_browser_scenario`/`inspect_web_page` for renderer and main-process behavior. Static JS and .NET inspection need no native engine.
- **Android APK**: use the android/apktool/adb families (decode, inspect, and — when authorized and a device is in scope — dynamic `frida`/`adb` observation).

Keep sessions scoped: `open_binary` → analyze → `close_binary`. Errors return `isError:true` with `{"error": ...}`; treat them as evidence gaps, not conclusions.

## Map REA evidence into Evidence → Finding → Path

REA returns a canonical Evidence record; map it into the repository contract in `skills/ops/evidence-finding-path.md`. Do not invent conclusions beyond what REA reports.

- **Evidence (`E-{nnn}`):** read `structuredContent.normalized_result` and `structuredContent.evidence_id`. Record the REA `evidence_id` in the Evidence `source_ref`; set `source_type: command`; put the exact MCP/CLI call in `repro_command`; desensitize the key data into `raw_excerpt`. When you run `export_evidence_bundle`, save its output under the case root, record its SHA-256 as `content_hash`, and set `artifact_path` to that file. `raw_result` may be a provider repr or `null`; never treat `null` as confirmation.
- **Finding (`F-{nnn}`):** reference the REA-derived Evidence ids. Cap `confidence` using REA's `limitations` arrays, `residual_unknowns`, and `coverage.status`: if `coverage.status: unknown`, confidence is at most `medium`. `analysis_profile` is always present — record it so the coverage basis is auditable.
- **Path (`P-{nnn}`):** carry REA `limitations` and `residual_unknowns` into `residual_risks`. An attack-path terminus that claims access or data exfiltration MUST rest on validated evidence.
- **No single-item auto-promotion:** one REA evidence item MUST NOT silently promote a Finding to `validated`. Validation SHOULD rest on ≥2 independent Evidence items (best: 1 static + 1 dynamic). If only one is available, keep the Finding `candidate`/preliminary, record a `residual_risk` and require human confirmation, and log `E-insufficient-evidence` for the blocked promotion.

Review the chain read-only before promoting:

```text
python3 skills/case-review/scripts/review_case.py work/<case> --verify-hashes --strict
```

## Fallback when REA is unavailable

If REA is not registered, cannot open the target, or its provider is missing, hand back to the PRIMARY skill chosen by routing:

- Native binary → `ida-reverse`, `ghidra-reverse` (`reverse-engineering`), `binary-ninja-reverse`, or `radare2`.
- Electron / JavaScript → `js-reverse`.
- Android APK → `apk-reverse`.
- .NET → `dotnet-reverse`; thick client → `thick-client`.

REA being absent must never block a task; the existing skill completes it.

## Output

Report concrete evidence: REA `evidence_id`, the engine/`analysis_profile` used, addresses or symbols, supporting strings/imports, confidence, and reproduction commands. Keep the Evidence → Finding → Path chain used by the rest of the repository.
