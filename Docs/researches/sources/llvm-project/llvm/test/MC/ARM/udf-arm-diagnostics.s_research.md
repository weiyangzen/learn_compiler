# Research: sources/llvm-project/llvm/test/MC/ARM/udf-arm-diagnostics.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/udf-arm-diagnostics.s`
Purpose: negative ARM-mode tests for `udf`, rejecting predicated form `udfpl` and out-of-range immediate `#65536`. Integration role is parser diagnostic coverage for undefined-instruction trap encoding. Study note: the predication rule is shared conceptually with Thumb variants but diagnostics differ by mode.
