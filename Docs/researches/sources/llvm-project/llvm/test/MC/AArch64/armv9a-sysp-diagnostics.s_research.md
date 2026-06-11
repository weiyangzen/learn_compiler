# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9a-sysp-diagnostics.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9a-sysp-diagnostics.s`
- Purpose: rejects invalid `tlbip` aliases.
- Important symbols/configuration: exhaustive list of `tlbip` operands such as `ALLE*`, `ASIDE1*`, `PAALL*`, `VMALLE1*`, `VMALLS12E1*`, `VMALLWS2E1*`; every one is expected to produce “invalid operand for TLBIP instruction”.
- Dependencies: single `not llvm-mc` run.
- Integration role: fences off unsupported `tlbip` mnemonic aliases so they are not accidentally accepted from the underlying `sysp` encoding space.
- Risks/study notes: diagnostic-only and string-sensitive. This complements the positive `armv9a-tlbip.s` file by defining the alias boundary.
