# Neutral Terminology

Use this guide for original reverse-skill technical documents. These include analysis notes, reports, patch notes, and new or revised technical files in `skills/<module>/`.
Use **precise engineering terms** to distinguish observations, inferences, and actions.
Record addresses, functions, or bytes when you have evidence. Do not use neutral terms to hide the nature of an action or its security impact.

> This guide applies to new and revised content, including defensive references written for this repository
> (see [Provenance](../reverse-skill/kb/defensive/PROVENANCE.md)). You do not have to revise historical copies.

## 1. Terminology table

| Original term | Precise term | When to use it |
|---|---|---|
| Cracking | Mechanism analysis | Use only for analysis that explains a mechanism without changing its protection. If you observe that someone removed the protection, say so. |
| bypass | Control flow redirection | Use only if the evidence shows a change in control flow. If the result bypasses a control, identify that control. |
| Antivirus evasion | Detection evasion; reduced detection scope | Use the first term for evasion. Use the second only when defenders narrow the scope of a detection rule. |
| Unpacking | Runtime image observation, dump, or reconstruction | Choose the term that the evidence supports. Signs of unpacking do not prove that reconstruction is complete. |
| patch (general) | See Patch pattern names below | Record the type and impact of the change you observed. Distinguish planned changes from test results. |

> Extend this table when necessary. If a colloquial term is not listed, identify the technical action that it describes.
> Use the format `<object> + <action type>`. Do not invent vague terms.

## 2. Patch pattern names

**Do not** write “changed a few bytes” or “patched it” in technical documents about a patch.
Select a specific pattern from the table, or add one:

| Pattern name | Description | What to record in a defensive diff report |
|---|---|---|
| NOP fill | Fill with NOP instructions | Affected module, offset range, and hashes of the original and comparison samples |
| branch override | Override a branch | Affected function, observed branch differences, and impact |
| immediate patch | Change an immediate value | Affected operand, comparison source, and difference in values |
| return-value substitution | Substitute a return value | Function, test fixture, and observed difference in return values |
| pubkey substitution | Substitute a public key | Expected and observed public key fingerprints, their sources, and the approved rotation record |

Name new patterns in the format `<action> + <target>` (for example, `string-table substitution` or
`import-redirect patch`). Add them to this table.

## 3. Required final section: Evidence and Verification

**Every new or revised technical document MUST** end with an Evidence and Verification section.
If you revise only one standalone section of a report, put it at the end of that section.
If you cannot determine a value, enter `unknown`. Do not omit any of the three fields:

```markdown
## Evidence and Verification

- Success criterion: <observable result that supports the conclusion, or unknown>
- Verification method: <sample version, comparison, record, or test fixture for an independent check, or unknown>
- Failure condition: <counterexample, test failure, or condition that prevents a conclusion, or unknown>
```

This guide does not change the [authorization gate](../../AGENTS.md). A reference to external technical content does not grant permission to act.

## Evidence and Verification

- Success criterion: The reader can distinguish observations, inferences, and unknowns. The reader can find evidence that supports each conclusion.
- Verification method: Check that the final section of a new technical document has all three fields. Use its verification method to check the conclusions.
- Failure condition: A field is missing, the document marks an unchecked result as verified, or a renamed action hides the affected security control.
