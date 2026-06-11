# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyISelLowering.h

Source group: `group-006605-f55c1d26ea01`
Grouped report: `Docs/researches/groups/group-006605-f55c1d26ea01_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyISelLowering.h`
- Purpose: declaration surface for `WebAssemblyTargetLowering`.
- Important symbols/configuration:
  - Exposes overrides for type/legalization policy, ABI lowering, intrinsic handling, custom inserters, known-bits reasoning, vector preferences, DAG combines, and all custom lowerers (`Lower*` methods).
  - Keeps `const WebAssemblySubtarget *Subtarget` as private backend state.
  - Declares `WebAssembly::createFastISel(...)`.
- Dependencies/integration:
  - This header defines the contract implemented by `WebAssemblyISelLowering.cpp` and consumed by the target machine / SelectionDAG pipeline.
- Risks:
  - Large private surface means backend behavior is spread across many custom hooks; interface drift between declaration and implementation would be painful.
- Study notes:
  - Good map file: the method list reflects the backend’s main specialization areas even without reading implementation details.
