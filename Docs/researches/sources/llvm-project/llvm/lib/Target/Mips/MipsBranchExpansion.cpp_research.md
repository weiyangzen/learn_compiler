# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsBranchExpansion.cpp

Source group: `group-006533-91ba00865889`
Grouped report: `Docs/researches/groups/group-006533-91ba00865889_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsBranchExpansion.cpp`
- Purpose: late `MachineFunctionPass` that alternates between two layout-sensitive fixes: expanding out-of-range MIPS branches into longer sequences, and inserting `nop`s for hazard slots (`forbidden`, FPU delay, load delay, `mflo/mfhi` hazards).
- Important symbols:
  - `MBBInfo`: per-basic-block cached size, pending branch, and computed offset.
  - `splitMBB()`: normalizes blocks so each block ends with at most one direct branch, simplifying range logic.
  - `computeOffset()` / `computeOffsetFromTheBeginning()`: byte-distance calculations used for branch reachability and jump-segment checks.
  - `expandToLongBranch()`: main expander; emits different long-branch sequences for PIC vs non-PIC, O32 vs N64, R6 vs pre-R6, and microMIPS special cases.
  - `handleSlot()` / `handleMFLOSlot()`: generic hazard walkers that look across block boundaries and insert bundled `nop`s when the next real instruction is unsafe.
  - CLI flags: `skip-mips-long-branch`, `force-mips-long-branch`.
- Dependencies:
  - Heavy use of `MipsInstrInfo` and `MipsSubtarget` for opcode selection, range checks, hazard predicates, delay-slot behavior, and mode checks.
  - Uses `MipsABIInfo` and `MipsTargetMachine` to choose ABI-specific registers/opcodes and PIC sequences.
  - Relies on MC-layer pseudo lowering for `LONG_BRANCH_*` pseudo instructions with `%hi/%lo`-style relocations.
- Integration role: runs after delay-slot filling; it is the backend cleanup that makes final control-flow encoding legal after block sizes and hazard padding settle.
- Risks:
  - File explicitly documents known gaps: pc-region jumps across 256MB segments, pseudo `bc` / `b`, and incorrect assumptions for `beqz16`/`bnez16`.
  - The pass mutates CFG and instruction bundling repeatedly; wrong block-size accounting would cascade into bad reachability decisions.
  - Hazard handling loops until stable, so any non-monotonic transform here would threaten convergence.
- Study notes:
  - Read `runOnMachineFunction()` first: it shows the pass’s fixed-point structure.
  - Then compare the PIC and non-PIC branches in `expandToLongBranch()`; that is the core ABI/codegen policy.
