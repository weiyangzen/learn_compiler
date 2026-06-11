# Research: sources/llvm-project/llvm/lib/Target/LoongArch/TargetInfo/LoongArchTargetInfo.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/TargetInfo/LoongArchTargetInfo.h`
- Purpose: declares LoongArch target singleton accessors.
- Important symbols: `getTheLoongArch32Target`, `getTheLoongArch64Target`.
- Integration role: shared declaration consumed by MC and codegen registration code.
- Study note: intentionally minimal, keeping `TargetInfo` decoupled from implementation details.
