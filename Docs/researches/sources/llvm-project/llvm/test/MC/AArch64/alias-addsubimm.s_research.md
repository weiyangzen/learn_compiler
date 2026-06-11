# Research: sources/llvm-project/llvm/test/MC/AArch64/alias-addsubimm.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/alias-addsubimm.s`
- Purpose: aliasing and negative-immediate behavior tests for add/sub immediate instructions and compare aliases.
- Important symbols/configuration: contrasts default printing with `-M no-aliases`; `+no-neg-immediates` must reject syntactic forms that rely on negative-immediate rewriting.
- Dependencies/integration: assembler parsing, alias canonicalization, feature-bit `NegativeImmediates`, and printer behavior.
- Risks/study notes: this file is a compact specification for how `add #-N` rewrites to `sub #N`, and how `cmp`/`cmn` map to `subs/adds` with zero register operands.
