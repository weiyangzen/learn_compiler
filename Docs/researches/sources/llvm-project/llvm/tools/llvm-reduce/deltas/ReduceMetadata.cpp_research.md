# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceMetadata.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceMetadata.cpp`
Generic metadata reducer for named metadata and metadata attachments on globals/functions/instructions. It exposes `-aggressive-named-md-reduction`, preserves `llvm.dbg.cu` when populated, and preserves `DILocation` on dbg intrinsics via `shouldKeepDebugIntrinsicMetadata`; otherwise it drops selected named nodes and metadata attachments. Dependencies are metadata APIs, remarking only simple list-like named metadata as safe for operand-level reduction. Risk is broad semantic loss, and aggressive named metadata reduction can ignore metadata-specific structure.
