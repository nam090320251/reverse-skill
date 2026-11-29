# reverse-skill PRIMARY fast path

> `scripts/master-route.ps1` and `scripts/master-route.sh` must follow the same routing contract. The platform changes the entry point, not the routing semantics.

## Execution contract

```text
1. Route the task before you act.
2. Give the PRIMARY path and a one-sentence reason.
3. Use case-init / scope.md (ops/scope-contract). Do not ACT on the target unless auth is granted.
4. Assign lead and specialist roles (ops/role-map).
5. Open the PRIMARY SKILL.md immediately. Follow ACTION REQUIRED.
6. Get tool paths only from tool-index. If a tool is missing, use bootstrap only for manifest capabilities.
7. Update timeline and workitems as you go. Use Evidence→Finding→Path for conclusions.
8. If no route matches, read the full routing.md table or propose a new skill.
```

### Windows

```powershell
powershell -File skills\scripts\master-route.ps1 -Hint "<user task>"
# By default, write work/master-route-<ts>/route-scope.md in the current project.
# If you run this command from another directory, specify the project root.
powershell -File skills\scripts\master-route.ps1 -Hint "<user task>" -ProjectRoot "C:\path\to\analysis-project"
powershell -File skills\scripts\case-init.ps1 -Hint "<user task>" -CaseName "my-case"
# By default, write the case to work/<case>/ in the current project.
# -PackageRoot remains supported. -ProjectRoot takes precedence.
powershell -File skills\scripts\case-init.ps1 -Hint "<user task>" -CaseName "my-case" -ProjectRoot "C:\path\to\analysis-project"
# Prepare for ACT in one step by specifying the authorization, target, and network profile:
powershell -File skills\scripts\case-init.ps1 -Hint "<task>" -CaseName "my-case" -AuthGranted -TargetUrl "https://target/" -NetworkProfile authorized_target_only
# Local offline sample:
powershell -File skills\scripts\case-init.ps1 -Hint "offline apk" -CaseName "my-sample" -Preset offline-sample -Sample ".\app.apk"
# Smoke test: verification, script parsing, and routing matrix checks (including Chinese Hint values).
powershell -File skills\scripts\smoke.ps1
# Check scope before ACT. If scope is not ready, the script exits with code 2.
# -Force is a compatibility parameter. It cannot bypass the gate.
powershell -File skills\scripts\case-guard.ps1 -CaseRoot work\my-case
# Append Evidence.
powershell -File skills\scripts\append-evidence.ps1 -CaseRoot work\my-case -Id E-001 -Title "..." -ReproCommand "..."
python3 skills/case-review/scripts/review_case.py work/<case> --verify-hashes --strict
```

### Linux / macOS / Kali

The core route and case workflow does not require PowerShell:

```bash
bash skills/scripts/master-route.sh --hint "<user task>"
bash skills/scripts/master-route.sh --hint "<user task>" --project-root "/path/to/analysis-project"
bash skills/scripts/case-init.sh --hint "<user task>" --case-name "my-case"
bash skills/scripts/case-init.sh --hint "<user task>" --case-name "my-case" --project-root "/path/to/analysis-project"
# Local offline sample:
bash skills/scripts/case-init.sh --hint "offline apk" --case-name "my-sample" --preset offline-sample --sample ./app.apk
# Check scope before ACT. --force is a compatibility parameter. It cannot bypass the gate.
bash skills/scripts/case-guard.sh --case-root work/my-sample
# Routing parity:
bash skills/scripts/test-routing.sh
bash skills/scripts/test-bootstrap-manifest.sh
python3 skills/case-review/scripts/review_case.py work/<case> --verify-hashes --strict
```

## Operational contracts (ops)

| Document | Purpose |
|------|------|
| `ops/IDENTITY.md` | Router package identity. This package is not a Z3r0 platform. |
| `ops/scope-contract.md` | Requirements to start work |
| `ops/evidence-finding-path.md` | Evidence chain |
| `case-review/SKILL.md` | Evidence graph review and report handoff |
| `ops/role-map.md` | Role-to-skill map |
| `ops/timeline-workitem.md` | Timeline and coverage |
| `ops/sandbox-profile.md` | Tool mapping |
| `ops/skill-supply-chain.md` | Safety gate for external skill/MCP installation |
| `references/community-security-skills.md` | Community skill references. Use for reference only. Do not merge them into this repository. |
| `reverse-engineering/references/re-agent-workflow.md` | RE: triage→static→dynamic→synthesis |
| `pentest-tools/references/recon-pipeline.md` | Authorized reconnaissance pipeline and evidence gate |

## Priority (high to low)

> Match the order of the `priority` array in `config/routing.json`. Change routing rules only in the JSON file. Then update this table. `verify-routing-coherence.ps1` reads this table.

| ID | Condition | PRIMARY |
|----|------|---------|
| **R4** | DSL VM / fireye / custom opcode VM | `reverse-engineering/dsl-vm-reverse/` |
| **R1** | APK / smali / jadx / apktool | `apk-reverse/` |
| **R2** | IPA / iOS / Objection / MobSF / mobile | `mobile-reverse/` |
| **R3** | JS signing / frontend encryption / jshook / CDP | `js-reverse/` |
| **R30** | Browser extension reverse engineering | `browser-extension-reverse/` |
| **R31** | macOS / Mach-O | `macos-reverse/` |
| **R33** | Go / Rust binaries | `go-rust-reverse/` |
| **R5** | .NET / dnSpy / de4dot / ConfuserEx | `dotnet-reverse/` |
| **R9** | Malicious samples / YARA / sandbox | `malware-analysis/` |
| **R21** | Protocols / Protobuf / PCAP protocol analysis | `protocol-reverse/` |
| **R22** | Ghidra / open-source decompilation | `ghidra-reverse/` |
| **R45** | Binary Ninja / Binja / HLIL / MLIL / Binary Ninja MCP | `binary-ninja-reverse/` |
| **R6** | IDA / decompilation / detailed disassembly analysis | `ida-reverse/` |
| **R7** | radare2 / r2 | `radare2/` |
| **R8** | Firmware / binwalk / IoT / EMBA | `firmware-pentest/` |
| **R34** | Hardware debug ports / UART/JTAG | `hardware-security/` |
| **R28** | OT / ICS / industrial control | `ot-ics/` |
| **R17** | pwn / ROP / stack exploitation | `pwn-chain/` |
| **R16** | N-day / patch diff | `patch-diff-exploit/` |
| **R18** | EDR / antivirus evasion / syscall | `edr-bypass-re/` |
| **R24** | Windows / AD / Kerberos / AD CS | `windows-ad/` |
| **R37** | Federated identity SAML/OIDC | `identity-federation/` |
| **R23** | Cloud / containers / K8s | `cloud-k8s/` |
| **R35** | Database security | `database-security/` |
| **R25** | Forensics / memory dumps / timelines | `digital-forensics/` |
| **R44** | OSINT / threat intelligence / public X IOC enrichment | `threat-intelligence/` |
| **R36** | Email / phishing analysis | `email-security/` |
| **R29** | Wi-Fi / wireless penetration testing | `wifi-wireless/` |
| **R38** | RF / SDR research | `radio-sdr/` |
| **R32** | Thick client security | `thick-client/` |
| **R26** | Code audit / SAST / Semgrep | `code-audit/` |
| **R27** | Threat hunting / detection engineering / blue team | `threat-hunting/` |
| **R10** | Attack chain / red team / lateral movement / full penetration test | `attack-chain/` |
| **R11** | Nmap / Nuclei / SQLMap / SRC / penetration testing tools | `pentest-tools/` |
| **R12** | API / GraphQL / BOLA / JWT attacks | `api-security/` |
| **R13** | SBOM / Trivy / supply chain | `supply-chain-security/` |
| **R14** | LLM / Prompt injection / Agent security | `llm-security/` |
| **R15** | bindiff / symbol migration / PDB | `binary-diff/` |
| **R19** | Browser and desktop automation | `browser-automation/` |
| **R40** | Case / Evidence graph review | `case-review/` |
| **R20** | Report / writeup | `docs-generator/` |
| **R39** | Diagrams / Mermaid / Graphviz / PlantUML / architecture diagrams | `diagram-generator/` |
| **R41** | CTF / AWD / cyber range (one entry point; do not list the 40 subskills) | `ctf-sandbox/` |
| **R0** | General reverse engineering / anti-debugging / OLLVM / unknown binaries | `reverse-engineering/` |

If no strong keyword matches, set PRIMARY to `R0`. Prompt the reader to open `routing.md`. Use it to resolve ambiguity, not as a second router.

## Optional backend (tool provider, not part of the priority table)

> REA (`rea-backend/`) is an optional tool provider, **not a route**. It does not appear in the priority table. Use routes/priority to select the PRIMARY skill first. Prefer REA as a supplemental tool source only for native, Electron, APK, .NET, or thick client targets, and only if its MCP tools are registered. Otherwise, use the PRIMARY skill's native toolchain without a warning. See the `backends` key in `config/routing.json` and `rea-backend/SKILL.md` for the contract.

- Check availability with the MCP tool `binary_session({}).tool_availability` or the read-only command `npx -y rea-agents@latest doctor --json`.
- If REA is not registered or cannot open the target, use the PRIMARY skill's native toolchain. Do not let a missing REA backend block the task.
- REA supplements these PRIMARY skills. Use the same PRIMARY skill when you fall back: native=`ida-reverse` / `ghidra-reverse` / `binary-ninja-reverse` / `reverse-engineering`; Electron=`js-reverse`; APK=`apk-reverse`; .NET=`dotnet-reverse`; thick client=`thick-client`.
- Map REA `evidence_id`, `limitations`, and `residual_unknowns` as described in `ops/evidence-finding-path.md`. Do not automatically mark a single REA evidence item as validated.

## Boundaries

| Task | Route |
|------|------|
| Orchestration of multiple task types for CTF only | PRIMARY `ctf-sandbox/` → sidecar `../CTF-Sandbox-Orchestrator/` |

## Reading order

```text
RULES.md → MASTER-ROUTING.md → PRIMARY SKILL.md
  → (optional) routing.md three-axis matrix / field-journal
  → tool-index.md → bootstrap → ACT
```
