# Research: sources/llvm-project/llvm/test/MC/AArch64/arm-poe2-tlbid-diagnostics.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm-poe2-tlbid-diagnostics.s`
- Purpose: negative diagnostics for `plbi` operations when optional register operands are used incorrectly.
- Important symbols/configuration: first run with `+poe2` only to ensure register-taking spellings are rejected; second run with `+poe2,+tlbid` still rejects ops that never take a register.
- Dependencies/integration: exercises feature-combination-sensitive operand validation.
- Risks/study notes: this file shows that `tlbid` expands the operand space only for some `plbi` opcodes, not uniformly across the mnemonic family.
