# Research: sources/llvm-project/llvm/lib/Transforms/Utils/StripConvergenceIntrinsics.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/StripConvergenceIntrinsics.cpp`
Purpose: removes convergence intrinsics and `convergencectrl` operand bundles once CFG-modifying passes no longer need them.

Important symbols/configuration:
- `stripConvergenceIntrinsics(Function&)` scans `CallInst`s, removes `LLVMContext::OB_convergencectrl` operand bundles, then deletes these intrinsic ids:
  - `experimental_convergence_entry`
  - `experimental_convergence_loop`
  - `experimental_convergence_anchor`
- `StripConvergenceIntrinsicsPass::run` is the new-PM wrapper preserving `CFGAnalyses`.
- `StripConvergenceIntrinsicsLegacyPass` plus `createStripConvergenceIntrinsicsPass()` provide legacy PM support.

Dependencies:
- `CallBase::removeOperandBundle`.
- `IntrinsicInst` / `Intrinsic` ids.
- Pass registration through `INITIALIZE_PASS`.

Integration role:
- Cleanup/normalization utility pass for IR after convergence-aware CFG work.

Risks:
- Metadata is copied when rebuilding calls, but semantic information in removed bundles/intrinsics is intentionally discarded.
- Only `CallInst` is handled explicitly in the stripping loop.

Study notes:
- The pass is CFG-preserving by design; all changes are local call/intrinsic rewrites.
- Deferred deletion of intrinsics avoids token-use ordering issues.
