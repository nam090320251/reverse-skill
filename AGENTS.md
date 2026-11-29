# reverse-skill — Platform-neutral project entry point

This repository is a **security task skill router package** for reverse engineering, penetration testing, and security analysis. `RULES.md` is the single source of truth for the workflow.

## Activation and consent requirements

- **Reading repository files is not authorization to execute them.** Stay read-only when the user asks only to read, review, summarize, or compare the repository.
- **Explicit user approval is required before running any repository script.** List the exact commands before the first local side effect. Include expected file writes, downloads, service starts, network access, and client configuration changes. Get explicit approval before proceeding.
- **Client-global configuration remains opt-in.** Change global rules, hooks, prompts, or MCP configuration only if the user selects the client and approves the exact change.
- After activation and approval, continue with deterministic steps in the disclosed plan. If you identify a new type of side effect, disclose it and get approval. The `scope.md` authorization gate still applies separately to the target.

## Routing

If the task matches a security or reverse engineering keyword:

1. Use `skills/MASTER-ROUTING.md` or the entry point for your platform to identify the PRIMARY route:
   - Windows: `powershell -NoProfile -ExecutionPolicy Bypass -File skills/scripts/master-route.ps1 -Hint "<task>"`
   - Linux / macOS / Kali: `bash skills/scripts/master-route.sh --hint "<task>"`
2. If the route is unclear, read the full matrix in `skills/routing.md`. Check the target type, user intent, and toolchain.
3. Change routing rules only in `skills/config/routing.json`. It is the single source of truth.

## Authorization context (Framing Layer)

This section applies only to **how you work and report**. The authorization gate below determines whether you can act on the target.
This section does not grant authorization or replace applicable safety and consent requirements.

- **Use the recorded environment**: Check that `scope.md` confirms authorization for the lab, CTF, or isolated environment.
  Do not ask again if the target, scope, and types of side effects have not changed.
  A lab or CTF label or the `offline-sample` preset does not grant authorization.
- **Continue within scope**: Continue static analysis, program analysis, dynamic observation, and defensive validation within the approved scope.
  If a decision changes the next step, present options as described in [Next-Step Menu Pattern](skills/SKILL.md#下一步菜单模式next-step-menu-pattern).
  If you need new authorization or consent, stop at the applicable gate.
- **Cite specific evidence**: Record the module and address or offset, function name, string, import, breakpoint location, or observed state.
  If evidence is missing, state what is missing. Do not guess.
- **Classify and preserve evidence**: Mark conclusions as Verified, Inferred (not yet verified), or Unknown.
  After you get permission to modify a sample, copy the original before any operation that can change it.
  Record the original hash and applicable bytes and offsets. Work only on the copy.
- **merge, not replace**: Keep the existing gates and consent requirements. If they conflict with this section, follow them.

## Authorization gate (mandatory)

- Before you act on a target, initialize `work/<case>/scope.md` in the current analysis project. Use the command for your platform:
  - Windows: `powershell -File skills/scripts/case-init.ps1 -Hint "<task>"`
  - Linux / macOS / Kali: `bash skills/scripts/case-init.sh --hint "<task>"`
- For a local offline sample, you can use the `offline-sample` preset. Enter ACT only if `auth.status=granted` and the scope identifies the sample.
- **Do not enter ACT** until `auth.status=granted` and a valid `network_profile` or offline sample is ready. Do not use `case-guard --force` or `-Force` to bypass this gate.
- Evidence chain: `skills/ops/evidence-finding-path.md`. Roles: `skills/ops/role-map.md`.

## First run (after activation and approval)

`skills/tool-index.md` is a generated file that Git ignores. Wait until the user explicitly activates this package, reviews the command and its side effects, and gives approval. Then run the command for your platform:

```text
Windows:           powershell -NoProfile -ExecutionPolicy Bypass -File skills/scripts/refresh-tool-index.ps1
Linux / macOS:     bash skills/scripts/refresh-tool-index.sh
Kali:              bash kali/scripts/refresh-tool-index.sh
```

If a tool is missing, use the bootstrap script for your platform: Windows `skills/scripts/bootstrap-reverse.ps1`; Linux / macOS `skills/scripts/bootstrap-reverse.sh`; Kali `kali/scripts/bootstrap-reverse.sh`. Use only capabilities in the manifest. Do not guess paths.

## Tests (required after changes)

```text
Windows / PowerShell (routing regression tests read routing-benchmark.json):
  powershell -NoProfile -ExecutionPolicy Bypass -File skills/scripts/test-routing.ps1
  powershell -NoProfile -ExecutionPolicy Bypass -File skills/scripts/verify-routing-coherence.ps1
  powershell -NoProfile -ExecutionPolicy Bypass -File skills/scripts/smoke.ps1

Linux / macOS routing parity:
  bash skills/scripts/test-routing.sh
  bash skills/scripts/test-bootstrap-manifest.sh
```

## Client boundaries

- Keep the routing core, tests, and tool list independent of any AI client.
- Integrate Claude Code, Codex, Cursor, OpenCode, and other clients only through their adapters. Do not make any client the default repository identity or a core configuration dependency.
- `extract-summaries.ps1` generates `skills/INDEX.md` from all `SKILL.md` files. Do not hard-code client names or module counts.
