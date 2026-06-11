# Research: sources/llvm-project/llvm/lib/Transforms/IPO/FatLTOCleanup.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/FatLTOCleanup.cpp`
- Purpose: removes `llvm.type.checked.load` instrumentation that should remain in embedded LTO bitcode but must not survive the non-LTO side of FatLTO compilation.
- Important symbols/configuration: `cleanUpTypeCheckedLoad()` handles both normal and relative variants; it rebuilds the `{ptr, i1}` result with a real load and constant `true`.
- Dependencies/integration: uses `Intrinsic::type_checked_load`, `type_checked_load_relative`, and `load_relative`; operates by rewriting intrinsic users then deleting now-unused intrinsic declarations.
- Risks/study notes: this pass assumes the frontend-generated checked-load idiom and intentionally destroys the failure path semantics by forcing success, expecting later CFG simplification to eliminate dead traps. It only touches explicit intrinsic users visible in the module.
