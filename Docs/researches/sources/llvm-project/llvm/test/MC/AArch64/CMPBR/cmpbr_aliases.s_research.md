# Research: sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr_aliases.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr_aliases.s`
Purpose: positive alias canonicalization test. Important content shows aliases like `cbble`, `cbblo`, `cbhls`, `cbge`, `cble`, `cbls`, and `cblt` re-encoding to canonical `cbb*`, `cbh*`, or base `cb*` instructions, sometimes swapping operand order or adjusting immediates by one. Dependencies/integration: `llvm-mc --show-encoding --show-inst` with `+cmpbr`. Risks/study notes: this file is the clearest statement of alias lowering semantics.
