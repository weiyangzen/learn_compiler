# Research: sources/llvm-project/llvm/test/TableGen/VarLenEncoder.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/VarLenEncoder.td`
Positive `-gen-emitter` test for variable-length instruction encoding. `MyVarInst`, `MyMemOperand`, `MemOp16`, and `MemOp32` exercise `ascend`/`descend`, operand references, slices, hi/lo normalization, sub-operand addressing, and custom encoders, with `FOO16`/`FOO32` checking exact emitted bit widths and insertion code. It directly validates binary-emitter generation.
