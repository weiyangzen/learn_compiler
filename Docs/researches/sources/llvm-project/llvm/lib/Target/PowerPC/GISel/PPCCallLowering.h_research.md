# Research: sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCCallLowering.h

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCCallLowering.h`
- Purpose: declares the PowerPC GlobalISel call-lowering classes.
- Important symbols: `PPCCallLowering`, abstract helper `PPCIncomingValueHandler`, and concrete `FormalArgHandler`.
- Integration: wraps target-specific behavior around LLVM’s generic `CallLowering` framework and isolates the “mark physical register live-in” policy.
- Risks: `StackUsed` is an exposed data member with no constructor initialization in this header, so consumers must be careful about initialization discipline in the implementation.
- Study notes: `PPCIncomingValueHandler` is structured for reuse beyond formal args, which suggests future expansion to call-result handling or other incoming-value contexts.
