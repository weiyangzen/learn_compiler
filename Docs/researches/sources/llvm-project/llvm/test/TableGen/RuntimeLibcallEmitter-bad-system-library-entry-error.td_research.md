# Research: sources/llvm-project/llvm/test/TableGen/RuntimeLibcallEmitter-bad-system-library-entry-error.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RuntimeLibcallEmitter-bad-system-library-entry-error.td`
Purpose: negative test for invalid `SystemRuntimeLibrary` contents. Important symbols are `SOME_FUNC`, `func_a`, `isTargetArchA`, and `TheSystemLibraryA` containing raw `SOME_FUNC`; dependency is `RuntimeLibcallsImpl.td` and runtime-libcall emitter. Integration role: expects an error that entries must be `RuntimeLibcallImpl`-like records, with note pointing to the offending runtime-libcall record. Risk/study note: validates schema strictness for library-set composition.
