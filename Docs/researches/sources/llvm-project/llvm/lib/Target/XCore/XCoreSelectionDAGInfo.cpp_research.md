# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreSelectionDAGInfo.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreSelectionDAGInfo.cpp`
Adds one XCore-specific SelectionDAG lowering hook for `memcpy`. `EmitTargetCodeForMemcpy` chooses a specialized `MEMCPY_ALIGN_4` libcall when inlining is not forced, alignment is at least 4, and the size is provably a multiple of 4; otherwise it returns empty to let generic lowering handle it. It depends on `SelectionDAG`, `TargetLowering`, libcall configuration, and the target’s pointer type. Risk/study note: this optimization only fires if the runtime libcall is configured and available.
