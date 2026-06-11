# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreSubtarget.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreSubtarget.h`
Declares the XCore subtarget object and exposes the owned per-target helper objects. Important members are `InstrInfo`, `FrameLowering`, `TLInfo`, and `TSInfo`, with overrides returning each plus register info through `InstrInfo`. It depends on frame lowering, isel lowering, instr info, selection DAG info, and generated subtarget metadata. Study note: the target uses a single subtarget instance layout with component ownership centralized here.
