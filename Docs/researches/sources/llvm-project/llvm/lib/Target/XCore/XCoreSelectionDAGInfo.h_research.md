# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreSelectionDAGInfo.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreSelectionDAGInfo.h`
Declares XCore’s `SelectionDAGGenTargetInfo` subclass. The only specialized API is `EmitTargetCodeForMemcpy`, which makes this class a focused target hook rather than a broad customization point. It depends on generated SDNode enums from `XCoreGenSDNodeInfo.inc` and is owned by `XCoreSubtarget`. Study note: most XCore DAG specialization happens elsewhere; this class is intentionally minimal.
