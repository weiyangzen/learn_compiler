# Research: sources/llvm-project/llvm/test/TableGen/RuntimeLibcallEmitter-calling-conv.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RuntimeLibcallEmitter-calling-conv.td`
Purpose: tests libcall availability emission with explicit and default calling conventions. Important symbols are runtime libcalls `SDIVREM_I8`, `UDIVREM_I16`, `MALLOC`, implementations `__divmodqi4`, `__udivmodhi4`, libraries `AVRLibrary`, `AVRHurdLibrary`, `MSP430LibraryWithCondCC`, and predicates `isAVR`, `isAVRHurd`, `isMSP430`; dependency is runtime-libcall emitter. Integration role: verifies generated code can bulk-set a default calling convention, override subsets with `LibcallsWithCC`, and guard subsets with additional predicates. Risk/study note: this file is about metadata emission, not actual ABI lowering correctness.
