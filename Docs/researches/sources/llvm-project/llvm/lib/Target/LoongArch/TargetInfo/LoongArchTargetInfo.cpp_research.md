# Research: sources/llvm-project/llvm/lib/Target/LoongArch/TargetInfo/LoongArchTargetInfo.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/TargetInfo/LoongArchTargetInfo.cpp`
- Purpose: defines target singletons and registers LoongArch targets with LLVM.
- Important symbols: `getTheLoongArch32Target`, `getTheLoongArch64Target`, `LLVMInitializeLoongArchTargetInfo`.
- Dependencies: `TargetRegistry`, `Triple`.
- Integration role: first registration point enabling target lookup by triple/name; notes JIT support difference (`loongarch64` true, `loongarch32` false).
- Risks: target names/architectures are stringly-typed registration surface used by tools and driver plumbing.
