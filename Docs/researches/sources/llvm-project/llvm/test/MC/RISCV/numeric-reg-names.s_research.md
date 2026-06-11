# Research: sources/llvm-project/llvm/test/MC/RISCV/numeric-reg-names.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/numeric-reg-names.s`
Integer register numeric-printing coverage. It systematically proves all ABI aliases (`zero`, `ra`, `sp`, `fp`, `a*`, `s*`, `t*`) print as `x0`-`x31` under `-M numeric`; use it as the baseline for GPR name canonicalization.
