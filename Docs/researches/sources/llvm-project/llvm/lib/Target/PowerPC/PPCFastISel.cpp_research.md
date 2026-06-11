# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCFastISel.cpp

Source group: `group-006547-3704a54b826d`
Grouped report: `Docs/researches/groups/group-006547-3704a54b826d_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCFastISel.cpp`
- Purpose: PowerPC64 ELF fast instruction selector for a limited subset of IR, bypassing SelectionDAG for simple code paths.
- Important symbols/configuration:
  - `PPCFastISel` overrides `fastSelectInstruction`, constant/allocation materialization, load folding, and call lowering.
  - Addressing model:
    - `struct Address` with `RegBase` or `FrameIndexBase` plus signed offset.
    - `PPCComputeAddress`, `PPCSimplifyAddress`, `PPCEmitLoad`, `PPCEmitStore`.
  - Selection helpers cover loads/stores, conditional branches, indirect branches, integer extends/truncs, FP/int conversions, small integer binary ops, returns, and simple direct calls.
  - Constant/global materialization:
    - `PPCMaterializeInt`, `PPCMaterializeFP`, `PPCMaterializeGV`
    - handles TOC-based addressing and code-model-specific sequences.
  - Call handling:
    - `processCallArgs`, `finishCall`, `fastLowerCall`
    - only simple direct non-tail, non-vararg, non-PC-relative calls.
  - Factory: `PPC::createFastISel(...)` returns non-null only for PPC64.
- Dependencies:
  - Heavy use of `PPCSubtarget`, `PPCFunctionInfo`, calling-convention lowering (`CCState`, `CC_PPC64_ELF_FIS`, `RetCC_PPC64_ELF_FIS`), register-class constraints, and TOC conventions.
  - Includes generated matcher fragments via `PPCGenFastISel.inc`.
- Integration role:
  - Acts as an opportunistic front-end for simple instruction lowering; unsupported or complex cases deliberately fall back to SelectionDAG.
  - Explicitly preserves PowerPC-specific constraints like “no R0/X0” for address/immediate contexts and TOC liveness on calls.
- Risks:
  - Coverage is intentionally partial; the top-of-file `TBD` list is still materially relevant.
  - `isLoadTypeLegal` checks `VT` after `isTypeLegal` failure; this is safe only if `VT` was initialized by `getValueType` along that path.
  - Many paths encode ABI/subtarget assumptions directly, especially around SPE, VSX, endianness, and code model.
- Study notes:
  - Read this as a collection of small target-specific lowerings, not a complete selector.
  - The most important themes are register-class repair, TOC/global-address formation, and stack-slot mediated FP/int moves where direct ISA moves are unavailable or not used.
