# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFrameLowering.h

Source group: `group-006605-f55c1d26ea01`
Grouped report: `Docs/researches/groups/group-006605-f55c1d26ea01_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFrameLowering.h`
- Purpose: declares the WebAssembly-specific `TargetFrameLowering` implementation and the public helpers other lowering/isel code uses.
- Important symbols/configuration:
  - `RedZoneSize = 128` is the ABI policy constant for leaf-stack red-zone use.
  - Public API includes `emitPrologue`, `emitEpilogue`, `eliminateCallFramePseudoInstr`, `hasReservedCallFrame`, `isSupportedStackID`, `getDwarfFrameBase`, `needsPrologForEH`, `writeSPToGlobal`, and static helpers like `getLocalForStackObject`, `getSPReg`, `getFPReg`, and opcode selectors.
  - Constructor fixes stack growth down, 16-byte stack/transient alignment, and marks stack realignment supported.
- Dependencies/integration:
  - Included by instruction selection/lowering code that needs frame-object hoisting or target SP/FP/opcode lookup.
- Risks:
  - Header exposes several policy helpers as part of the backend contract; changes here ripple into DAG lowering and later passes.
- Study notes:
  - Private helpers split “needs local SP”, “needs SP writeback”, and “has BP”, which explains the branching in the `.cpp`.
