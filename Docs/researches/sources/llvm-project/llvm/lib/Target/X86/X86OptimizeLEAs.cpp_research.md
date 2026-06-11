# Research: sources/llvm-project/llvm/lib/Target/X86/X86OptimizeLEAs.cpp

Source group: `group-006627-47c5a71550c5`
Grouped report: `Docs/researches/groups/group-006627-47c5a71550c5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86OptimizeLEAs.cpp`
- `Purpose:` machine-function pass that removes redundant `LEA`s and reuses existing `LEA` results for load/store address formation, primarily for code-size wins and some redundant-address cleanup.
- `Important symbols/config:` `DisableX86LEAOpt`, stats `NumSubstLEAs`/`NumRedundantLEAs`, `MemOpKey` and its `DenseMapInfo`, `X86OptimizeLEAsImpl` methods (`findLEAs`, `removeRedundantLEAs`, `removeRedundantAddrCalc`, `chooseBestLEA`, `replaceDebugValue`), legacy and new-PM pass wrappers.
- `Dependencies:` X86 addressing-operand layout (`X86::Addr*`, `X86II::getMemoryOperandNo`), `MachineRegisterInfo`, `MachineSizeOpts`, profile summary and block frequency info, debug info expression rewriting.
- `Integration role:` runs as an X86 machine pass; `removeRedundantLEAs` is always attempted within a block, while load/store address substitution only runs under `shouldOptimizeForSize`.
- `Behavioral highlights:` keys memory operands by base/scale/index/segment plus “similar” displacement identity; can hoist a later `LEA` above a user in the same block; updates debug-value instructions to preserve address offsets when replacing a `LEA` result register.
- `Risks:` block-local only, so profitability is conservative. Correctness depends on operand-shape assumptions, 32-bit displacement fitting, register-class compatibility, and safe motion of post-dominating `LEA`s. Debug-info rewriting is delicate and easy to regress.
- `Study notes:` read `MemOpKey`/`isSimilarDispOp` first, then `isReplaceable` and `chooseBestLEA`; those define almost all legality/profitability rules.
