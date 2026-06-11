# Research: sources/llvm-project/llvm/test/TableGen/RuntimeLibcallEmitter-nested-predicates-error.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RuntimeLibcallEmitter-nested-predicates-error.td`
Purpose: negative test for nested libcall-set predicates. Important symbols are `LibcallImpls<(add func0, LibcallImpls<(add func1), isBar>), isFoo>` and `TheSystemLibrary`; dependency is runtime-libcall emitter. Integration role: expects a hard error that combining nested libcall-set predicates is currently unhandled. Risk/study note: explicitly documents an unsupported composition form.
