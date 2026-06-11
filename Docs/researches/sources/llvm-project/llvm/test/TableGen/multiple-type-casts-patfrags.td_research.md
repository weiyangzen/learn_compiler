# Research: sources/llvm-project/llvm/test/TableGen/multiple-type-casts-patfrags.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/multiple-type-casts-patfrags.td`
Purpose: checks pattern emission when one intrinsic returns multiple typed results and patterns explicitly cast result tuples. Key symbols are `GPR`, `int_foo`, `INSTR_FOO_I16_I32`, `INSTR_FOO_I32_I16`, and two `Pat<...>` rules; dependencies are `llvm/Target/Target.td` and `GlobalISelEmitterCommon.td`, with both SelectionDAG and GlobalISel backends exercised. Risks/study notes: multi-result type ordering is easy to mishandle, and this test locks down both generated matcher structure and opcode selection for mixed `i16/i32` result tuples.
