# Research: sources/llvm-project/llvm/unittests/Target/X86/X86SelectionDAGTest.cpp

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/X86/X86SelectionDAGTest.cpp`
Purpose: verifies `SelectionDAG::computeKnownBits` for x86 floating bitwise DAG nodes `X86ISD::FAND`, `FANDN`, and `FXOR`. Important symbols are the test fixture’s real `TargetMachine` configured as `x86-64-v4`, manual DAG construction with scalar/vector floating constants like `+0.0` and `-0.0`, and per-lane `computeKnownBits` via demanded-elts masks. Dependencies include asm parsing, `SelectionDAG`, `OptimizationRemarkEmitter`, `KnownBits`, and x86-specific DAG opcodes. Integration role: locks target-specific bit reasoning used before instruction selection on floating-domain logical ops. Study note: the tests explicitly interpret sign-bit behavior of IEEE zero constants, so they are good references for how x86 floating bitwise nodes expose integer-known-bits information.
