# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-mte-instructions.s

Source group: `group-007027-7b7c2089ca10`
Grouped report: `Docs/researches/groups/group-007027-7b7c2089ca10_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-mte-instructions.s`
- Purpose: broad instruction-table regression for AArch64 MTE/tagging instructions on C1 Ultra, spanning arithmetic tag ops and tag-aware loads/stores.
- Configuration: input is `%p/../Inputs/mte-instructions.s`; `llvm-mca -instruction-tables` plus `FileCheck`. This file is much wider than the others and checks both instruction properties and detailed resource mappings.
- Important symbols/data: covers `irg`, `addg`, `subg`, `gmi`, `subp/subps`, many `stg/stzg/st2g/stz2g/stgp` addressing forms, and `ldg/ldgm/stgm/stzgm`. Checks explicitly exercise `MayLoad`, `MayStore`, and `HasSideEffects (U)` behavior, especially for writeback/post-index and flag-setting forms. Arithmetic/tag-generation ops use scalar/flag resources; memory/tag ops hit load/store and data-path units with large aggregated pressure.
- Dependencies/integration: this is a combined semantic and scheduling test for the C1 Ultra MTE model. It validates that LLVM differentiates plain arithmetic tag ops from memory-tag ops and assigns load/store resources plus side-effect flags appropriately.
- Risks: highest maintenance burden in this subset. Many addressing-mode variants lock the exact same latency/resource pattern, so any backend change to memory-side modeling will cause large diffs. Because side effects, loads/stores, and writeback are all encoded here, schedule-class refactors can break multiple dimensions at once.
- Study notes: this file is the clearest visible source for how LLVM models MTE as a hybrid of scalar tag arithmetic and specialized memory traffic. The resource tables are especially useful for seeing which instructions are treated as pure LS traffic versus LS plus scalar writeback/flag work.
