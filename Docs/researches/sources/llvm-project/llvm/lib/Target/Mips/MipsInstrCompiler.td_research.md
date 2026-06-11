# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsInstrCompiler.td

Source group: `group-006535-afcfd3e3661e`
Grouped report: `Docs/researches/groups/group-006535-afcfd3e3661e_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrCompiler.td`
- Purpose: small TableGen fragment that normalizes shift-amount matching for compiler patterns.
- Important symbols/configuration: `shiftMask_32` and `shiftMask_64` are `PatFrag`s that accept `and`-masked shift counts when `isUnneededShiftMask(N, 5/6)` says the mask is redundant; the `foreach width = [32, 64]` block then defines `mshl_*`, `msrl_*`, and `msra_*` pattern fragments that match either raw shifts or shifts whose amount operand is already masked.
- Dependencies/integration: depends on TableGen `PatFrag`/`PatFrags`, `SDPatternOperator`, and a backend helper `isUnneededShiftMask`. These fragments are intended for use by later instruction-selection patterns so the selector accepts both canonical and pre-masked shift DAGs without duplicating patterns.
- Integration role: complements C++ DAG canonicalization by making shift instructions tolerant of common IR/legalizer forms like `shl x, (and y, 31)` or `srl x, (and y, 63)`.
- Risks: narrowly scoped to 32/64-bit shift-mask widths; if a shift-count form is not recognized by `isUnneededShiftMask`, selector coverage depends on separate patterns or combines. The file does not itself emit instructions; its effect is indirect through other `.td` consumers.
- Study notes: treat this as reusable matcher infrastructure, not a standalone instruction definition file. Its main value is reducing pattern duplication and explaining why masked shift counts can still select ordinary shift instructions.
