# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/addpl.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/addpl.s`
Positive test for `addpl` on `x` registers and `sp`, showing boundary values `-32`, `-1`, `0`, and `31` under `+sve` or `+sme`. Integration role is straightforward opcode/pretty-print coverage for scalar pointer arithmetic by predicate lengths.
