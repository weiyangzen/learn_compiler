# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerAggrCopies.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerAggrCopies.cpp`
Purpose: legacy `FunctionPass` that lowers large aggregate load-store copies and large/variable-size `llvm.mem*` intrinsics into explicit loops, avoiding problematic wide aggregate operations for NVPTX.

Key symbols/configuration: `NVPTXLowerAggrCopies`, `MaxAggrCopySize = 128`, `createMemCpyLoopKnownSize`, `expandMemCpyAsLoop`, `expandMemMoveAsLoop`, `expandMemSetAsLoop`. It preserves `StackProtector` and requires `TargetTransformInfoWrapperPass`.

Dependencies/integration: uses `DataLayout` for byte size, `TargetTransformInfo` for loop expansion helpers, and is scheduled in `NVPTXTargetMachine.cpp` just before instruction selection.

Risks: only handles aggregate copies in the narrow pattern `load` with one `store` user; unusual use graphs are ignored. The pass erases original instructions after expansion, so correctness relies on helper routines fully replacing semantics, including volatility/alignment.

Study notes: this is an IR canonicalization pass driven by NVPTX backend constraints, not a general optimizer.
