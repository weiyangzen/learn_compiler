# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFixIrreducibleControlFlow.cpp

Source group: `group-006605-f55c1d26ea01`
Grouped report: `Docs/researches/groups/group-006605-f55c1d26ea01_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFixIrreducibleControlFlow.cpp`
- Purpose: `MachineFunctionPass` that rewrites irreducible CFGs in WebAssembly machine IR into single-entry loops without linearizing general control flow. It operates recursively on single-entry regions, computes SCCs, and inserts dispatch/routing blocks only where needed.
- Important symbols:
  - `ReachabilityGraph` models region-local reachability, ignoring exits and branches back to the region entry. It tags SCC membership and collects loop entries per SCC.
  - `processRegion` is the main recursive driver: repeatedly fixes multi-entry SCCs, then recurses into loop SCCs once the current region is reducible.
  - `makeSingleEntryLoop` creates a `BR_TABLE_I32` dispatch block, a helper virtual register, per-entry routing blocks, and rewrites predecessor terminators/successors.
  - `addImplicitDefs` patches dominance/liveness fallout after CFG rewrites by inserting `IMPLICIT_DEF` for virtually all live vregs and moving `ARGUMENT_*` defs to the top of the entry block.
- Dependencies/integration:
  - Uses `MachineBasicBlock`, `MachineFunctionPass`, `MachineInstrBuilder`, `WebAssemblySubtarget`, and target opcodes such as `BR_TABLE_I32`, `CONST_I32`, `BR`, `IMPLICIT_DEF`.
  - Registered as `"wasm-fix-irreducible-control-flow"` and exposed via `createWebAssemblyFixIrreducibleControlFlow()`.
- Risks:
  - `addImplicitDefs` is intentionally heavy-handed and may weaken analyses or hide more precise liveness issues.
  - CFG rewriting depends on careful successor/terminator remapping and layout-predecessor heuristics; mistakes here would silently corrupt machine CFG structure.
  - SCC processing assumes region single-entry structure; debug assertions guard that only in `NDEBUG` builds.
- Study notes:
  - The pass chooses code size/minimal intervention over duplication.
  - Dispatch defaults are faked by reusing the last target because `br_table` requires one.
  - Determinism is enforced by sorting entries by `MachineBasicBlock` number before rewriting.
