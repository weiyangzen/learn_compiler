# Research: sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-64-intel.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-64-intel.s`
- Purpose: Intel-syntax version of the 64-bit NE-convert test suite.
- Important configuration: explicit memory types plus RIP-relative Intel spellings; includes the `{vex}`-forced `vcvtneps2bf16`.
- Dependencies/integration: Intel parser, typed memory operand checking, VEX encoder, RIP-relative parsing.
- Integration role: keeps Intel syntax and AT&T syntax in sync for a large, detail-heavy instruction family.
- Risks/study notes: because the source widths vary between `word`, `xmmword`, and `ymmword`, parser bugs would likely appear here before anywhere else.
