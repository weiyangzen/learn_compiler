# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySubtarget.h

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySubtarget.h`
Purpose: declares WebAssembly target feature state, lowering objects, and subtarget query APIs.

Important symbols/configuration:
- Feature booleans such as `HasAtomics`, `HasGC`, `HasTailCall`, `HasReferenceTypes`
- `SIMDEnum` with `NoSIMD`, `SIMD128`, `RelaxedSIMD`
- Core backend members: `FrameLowering`, `InstrInfo`, `TSInfo`, `TLInfo`
- Public predicates used by TableGen patterns, e.g. `hasSIMD128()`, `hasAddr64()`, `hasMultivalue()`

Dependencies:
- Includes WebAssembly lowering/instr/frame info headers
- Inherits generated `WebAssemblyGenSubtargetInfo`

Integration role:
- Central source of subtarget capability checks for instruction definitions, lowering, TTI, and pass decisions.
- Exposes GlobalISel interfaces via `getCallLowering`, `getInstructionSelector`, `getLegalizerInfo`, `getRegBankInfo`.

Risks:
- Boolean feature storage is extensive and hand-maintained; drift with generated feature definitions is possible.
- `SIMDLevel` encodes ordering semantics (`RelaxedSIMD >= SIMD128`) that callers rely on indirectly.
- `getRegisterInfo()` delegates through `InstrInfo`, so initialization order matters.

Study notes:
- The header shows which features are modeled as first-class backend predicates.
- `ParseSubtargetFeatures` is generated, but all downstream querying is through this class.
