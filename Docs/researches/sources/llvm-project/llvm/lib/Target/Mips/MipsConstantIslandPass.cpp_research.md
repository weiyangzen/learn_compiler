# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsConstantIslandPass.cpp

Source group: `group-006533-91ba00865889`
Grouped report: `Docs/researches/groups/group-006533-91ba00865889_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsConstantIslandPass.cpp`
- Purpose: MIPS16-specific `MachineFunctionPass` that turns inline constant loads into PC-relative constant-pool island loads and repeatedly repairs constant placement and short-branch reachability until layout converges.
- Important symbols/configuration:
  - CLI/test knobs:
    - `mips-align-constant-islands`
    - `mips-constant-islands-small-offset`
    - `mips-constant-islands-no-load-relaxation`
  - Core structs:
    - `BasicBlockInfo`: cached block offset/size.
    - `CPUser`: a constant-pool user, current entry, displacement limits, long-form alternative, and `HighWaterMark`.
    - `CPEntry`: placed constant-pool entry with refcount.
    - `ImmBranch`: immediate branch to be range-checked/fixed.
  - Main pipeline:
    - `prescanForConstants()`: rewrites `LwConstant32` into `LwRxPcTcp16` + CPI references.
    - `doInitialPlacement()`: creates end-of-function `CONSTPOOL_ENTRY` block, sorted by descending alignment.
    - `initializeFunctionInfo()`: scans sizes, “water” blocks, CP users, and immediate branches.
    - `handleConstantPoolUser()`: reuses in-range entries, relaxes to long-form load, or clones/moves entries into new islands.
    - `fixupImmediateBr()` / `fixupConditionalBr()` / `fixupUnconditionalBr()`: branch-length repair.
- Dependencies:
  - MIPS16-only `Mips16InstrInfo`.
  - `MachineConstantPool`, `MachineInstrBuilder`, CFG utilities, alignment utilities.
  - `MipsSubtarget::useConstantIslands()` gate and `MipsFunctionInfo`.
- Integration role: final layout-oriented codegen pass for MIPS16, where short PC-relative encodings make literal placement and branch repair tightly coupled.
- Risks:
  - The file itself calls out fragile math and repeated FIXME comments around range calculations and refactoring.
  - Convergence depends on monotonic movement plus `HighWaterMark`; failure triggers fatal errors after 30 iterations.
  - Inline asm sizing is treated conservatively; overestimation affects placement quality.
  - Branch repair changes instruction sizes and CFG, which then feeds back into CP reachability.
- Study notes:
  - Read `runOnMachineFunction()` for the fixed-point structure, then `handleConstantPoolUser()` and branch fixup helpers.
  - “Water” is the central concept: places after non-fallthrough blocks where islands can be inserted.
