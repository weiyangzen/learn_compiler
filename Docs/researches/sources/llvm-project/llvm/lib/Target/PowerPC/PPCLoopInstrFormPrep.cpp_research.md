# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCLoopInstrFormPrep.cpp

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCLoopInstrFormPrep.cpp`
- Purpose: `FunctionPass` that rewrites innermost loop memory-address recurrences so later PPC instruction selection can use preferred addressing forms: update/pre-inc, DS (4-byte aligned displacement), DQ (16-byte aligned displacement), plus optional “chain commoning” to reuse offsets and reduce pointer-register pressure.
- Important symbols:
  - Hidden tuning flags: `ppc-formprep-max-vars`, per-form limits (`ppc-preinc-prep-max-vars`, `ppc-dsprep-max-vars`, `ppc-dqprep-max-vars`), `ppc-formprep-prefer-update`, `ppc-formprep-update-nonconst-inc`, `ppc-formprep-chain-commoning`, and minimum profitability thresholds.
  - Data model: `BucketElement` and `Bucket` group loop memory ops by common `SCEVAddRecExpr` base/step.
  - Core methods: `collectCandidates`, `updateFormPrep`, `dispFormPrep`, `chainCommoning`, `rewriteForBase`, `rewriteForBucketElement`, `alreadyPrepared`, `getNodeForInc`.
- Dependencies:
  - Heavy on `LoopInfo`, `ScalarEvolution`, `SCEVExpander`, CFG utilities, `BasicBlockUtils`, `LoopUtils`, and optional `DominatorTree`.
  - Integrates with PPC subtarget feature checks (`hasAltivec`, `hasP9Vector`) and PPC intrinsics (`prefetch`, `ppc_vsx_lxvp/stxvp`).
- Integration role: runs per function, walks loop nest depth-first, inserts preheaders if needed, rewrites pointer PHIs/GEPs before backend lowering so later ISel/LSR can emit more profitable PowerPC memory forms.
- Risks:
  - Profitability is heuristic and option-gated; comments note several base-selection/commoning cases are intentionally incomplete.
  - Rewrites do `replaceAllUsesWith` on pointer values and then delete dead instructions/PHIs; correctness depends on SCEV matching, loop shape (`getLoopPredecessor`, latch), and safe expansion.
  - `alreadyPrepared` only recognizes some existing PHI shapes; missed matches can duplicate prep.
- Study notes:
  - Candidate collection first filters on pointer address space 0, loop-variant pointers, and affine add recurrences.
  - DS/DQ prep chooses a base by remainder bucket modulo 4/16.
  - Update-form prep prefers non-prefetch members as the chosen base.
  - Chain commoning is explicitly “manual-unroll shaped” and not a general optimizer.
