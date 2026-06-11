# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegColoring.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegColoring.cpp`
- Purpose: machine pass that “colors” virtual registers to reduce the total number of Wasm locals by coalescing non-overlapping live intervals.
- Important symbols/config: pass `WebAssemblyRegColoring`; helpers `computeWeight`, `buildVRegToDbgValueMap`, `undefInvalidDbgValues`.
- Dependencies/integration: needs `LiveIntervals` and `MachineBlockFrequencyInfo`; consults `WebAssemblyFunctionInfo` to skip stackified regs and update frame-base vreg if coalesced.
- Behavior notes: sorts intervals by live-in priority, spill weight, and position; assigns them to reusable colors when reg class and overlap constraints permit; then rewrites operands via `MRI.replaceRegWith`.
- Risks/study notes: skips functions with `exposesReturnsTwice()` to avoid setjmp/longjmp miscompiles. Debug-value handling is a major complexity: coalescing can silently change variable meaning unless conflicting `DBG_VALUE`s are explicitly undefed.
