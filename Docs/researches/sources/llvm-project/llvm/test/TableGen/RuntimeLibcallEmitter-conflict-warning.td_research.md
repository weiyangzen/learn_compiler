# Research: sources/llvm-project/llvm/test/TableGen/RuntimeLibcallEmitter-conflict-warning.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RuntimeLibcallEmitter-conflict-warning.td`
Purpose: tests warnings when multiple implementations satisfy the same runtime libcall in one system library. Important symbols are `func_a/b/c`, `other_func`, `dup0/1`, predicates `isTargetArchA/B/C`, and `TheSystemLibraryA/B/C`; dependency is runtime-libcall emitter with stderr capture. Integration role: verifies the last-listed impl wins in emitted availability sets while warnings enumerate conflicting impl names. Risk/study note: ordering in the `add` list is semantically important.
