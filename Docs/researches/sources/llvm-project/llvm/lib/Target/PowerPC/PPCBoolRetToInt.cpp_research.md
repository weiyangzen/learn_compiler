# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCBoolRetToInt.cpp

Source group: `group-006546-975df2f114e5`
Grouped report: `Docs/researches/groups/group-006546-975df2f114e5_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCBoolRetToInt.cpp`
- Purpose: IR `FunctionPass` that promotes selected `i1` value webs to `i32`/`i64` so PowerPC can keep them in GPRs instead of CRs when feeding calls/returns.
- Important symbols/configuration: `findAllDefs` walks backward through defining operands; `getPromotablePHINodes` computes a fixed point over `i1` PHIs whose uses/operands stay within `{PHI, CallInst, ReturnInst, Constant, Argument}`; `translate` emits `zext` or cloned PHIs; `runOnUse` rewires uses and inserts a `trunc` back to `i1` at the original use.
- Dependencies: relies on `TargetPassConfig` to obtain `PPCTargetMachine`/`PPCSubtarget`; preserves `DominatorTreeWrapperPass`; uses LLVM IR building primitives, not MIR.
- Integration role: a pre-codegen profitability cleanup for PowerPC-specific boolean handling. The comments explicitly frame it as a workaround until more global register-bank/gisel support exists.
- Risks: deliberately narrow legality model; anything outside constants/args/calls/PHIs aborts promotion. It skips rewriting call/constant operands internally, so it depends on ABI/IR shape assumptions staying valid.
- Study notes: the useful entry points are `getPromotablePHINodes` for legality and `runOnUse` for the actual rewrite pattern.
