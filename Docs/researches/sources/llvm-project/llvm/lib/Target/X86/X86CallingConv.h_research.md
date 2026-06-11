# Research: sources/llvm-project/llvm/lib/Target/X86/X86CallingConv.h

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86CallingConv.h`
- Thin interface header declaring the generated/custom X86 argument and return calling-convention entrypoints `CC_X86` and `RetCC_X86`.
- It depends on `CallingConvLower.h`, `CallingConv.h`, and X86 target descriptors so TableGen-generated and hand-written code share the same ABI hooks.
- Study note: this file is purely linkage/API surface; the real semantics live in `X86CallingConv.td` plus custom helpers from `X86CallingConv.cpp`.
