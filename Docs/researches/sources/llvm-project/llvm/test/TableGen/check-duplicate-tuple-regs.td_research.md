# Research: sources/llvm-project/llvm/test/TableGen/check-duplicate-tuple-regs.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/check-duplicate-tuple-regs.td`
Negative register-info test for duplicate register-tuple definitions. `GPR128_Aligned` intentionally redefines `R0_R1_R2_R3`, and tblgen must reject it. It protects tuple name uniqueness in generated register hierarchies.
