# Research: sources/llvm-project/llvm/test/MC/X86/CLFSH-32.s

Source group: `group-006952-a25173277dcf`
Grouped report: `Docs/researches/groups/group-006952-a25173277dcf_research.md`

## `sources/llvm-project/llvm/test/MC/X86/CLFSH-32.s`
- Purpose: 32-bit encoding test for legacy `clflush`.
- Important symbols/config: Same structure as `CLFLUSHOPT-32.s` but without operand-size prefix.
- Dependencies: X86 MC cache-flush instruction definitions, FileCheck.
- Integration role: Baseline regression test for the older `clflush` encoding and addressing forms.
- Risks: No decode checks, no feature gating, no register-invalid cases.
- Study notes: Useful side-by-side with `clflushopt` to see the only visible encoding difference is the `0x66` prefix.
