# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kISelLowering.h

Source group: `group-006526-2b570c5f78d1`
Grouped report: `Docs/researches/groups/group-006526-2b570c5f78d1_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kISelLowering.h`
- Purpose: declaration surface for the M68k `TargetLowering` subclass and related target ABI helpers.
- Important symbols/configuration: declares all custom lowering hooks, call/return lowering, TLS helpers, select/compare emitters, tail-call eligibility checks, and custom-inserter expansion. `convertSelectOfConstantsToMath()` is forced `true`, and `isOffsetFoldingLegal()` is overridden to always `false`.
- Dependencies: exposes interfaces used by generic LLVM codegen while depending on M68k-specific types like `M68kSubtarget`, `M68kTargetMachine`, `M68kMachineFunctionInfo`, and target DAG nodes defined elsewhere.
- Integration role: serves as the contract between generic SelectionDAG infrastructure and the implementation in `M68kISelLowering.cpp`; also documents which lowering problems are expected to be solved by target code rather than generic legalization.
- Risks: disabling global-address offset folding pushes more work onto instruction selection and pattern coverage; the header shows a large custom surface area, so changes in ABI/legalization rules can ripple broadly.
- Study notes: use this file as the index of backend lowering responsibilities; the private helper list maps almost one-to-one to the major code blocks in the `.cpp`.
