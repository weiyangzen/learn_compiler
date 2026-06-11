# Research: sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.h

Source group: `group-006619-12e0e80e9335`
Grouped report: `Docs/researches/groups/group-006619-12e0e80e9335_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.h`
- Purpose: main X86 `TargetLowering` interface for SelectionDAG lowering. It declares X86-specific legality, custom lowering, calling-convention, memory-access, atomic, tail-call, inline-asm, stack-protector, and vector/mask handling hooks.
- Important symbols/config:
  - `X86::RoundingMode` and `getRoundingModeX86` expose x87/MXCSR rounding-mode mapping.
  - Free helpers such as `mayFoldLoad`, `mayFoldIntoStore`, `isCalleePop`, `isExtendedSwiftAsyncFrameSupported`, `isConstantSplat` drive target-specific combines and ABI decisions.
  - `X86TargetLowering` contains dense override surface: `LowerOperation`, `ReplaceNodeResults`, `PerformDAGCombine`, `LowerFormalArguments`, `LowerCall`, `LowerReturn`, memory-access predicates, atomic-expansion choices, and many DAG simplification hooks.
  - Private helpers cluster around call lowering (`LowerCallResult`, `LowerMemArgument`, `EmitTailCallLoadRetAddr`, `ByValNeedsCopyForTailCall`), FP/int conversions, TLS/global address lowering, EH/SjLj, and custom inserters.
  - `X86MaskedGatherScatterSDNode` and subclasses wrap X86 gather/scatter DAG nodes with fixed operand conventions.
- Dependencies: pulls in `TargetLowering`, `MachineFunction`, `X86SelectionDAGInfo`, and forward-declares `X86Subtarget`/`X86TargetMachine`; nearly every decision is subtarget- and ABI-sensitive.
- Integration role: this is the contract between generic LLVM DAG infrastructure and X86-specific lowering code implemented across `.cpp` files, especially call lowering and late DAG/legalization behavior.
- Risks:
  - The interface is very wide; ABI, legalization, and combine behavior are coupled through many small hooks, so subtle subtarget changes can ripple widely.
  - Tail-call and byval support depend on stack layout assumptions encoded in helpers and comments; regressions here tend to be hard to diagnose.
  - Mask/vector special cases (`vXi1`, bf16/f16, x87/SSE interop) are easy places for type/legalization mismatches.
- Study notes: read this as an index. Trace a feature by locating its override here, then its implementation in the corresponding `.cpp`; the call-lowering cluster and mask/vector helpers are the most relevant to the other files in this work item.
