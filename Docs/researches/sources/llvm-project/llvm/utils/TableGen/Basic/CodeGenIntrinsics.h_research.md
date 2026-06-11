# Research: sources/llvm-project/llvm/utils/TableGen/Basic/CodeGenIntrinsics.h

Source group: `group-007274-58ff72d48b92`
Grouped report: `Docs/researches/groups/group-007274-58ff72d48b92_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/CodeGenIntrinsics.h`
- Purpose: public support layer for intrinsic-related TableGen backends.
- Important symbols: `CodeGenIntrinsic` with signature, memory effects, boolean flags, `ArgAttrKind`, `ArgAttribute`, `PrettyPrintArgInfo`; container helpers `CodeGenIntrinsicTable` and `CodeGenIntrinsicMap`.
- Dependencies/integration/risk/study notes: ties intrinsic parsing to `SDNodeProperties`, `DenseMap`, `SmallVector`, and LLVM mod/ref enums; this header defines the data contract consumed by `IntrinsicEmitter.cpp` and other emitters; study focus should be on index conventions (`ArgumentAttributes`, pretty-print arg indices) and how per-record flags map onto emitted IR metadata.
