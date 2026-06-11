# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopRotation.cpp

Source group: `group-006678-8e268ceea547`
Grouped report: `Docs/researches/groups/group-006678-8e268ceea547_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopRotation.cpp`
Purpose: thin loop-pass wrapper around `LoopRotation(...)`, exposing policy knobs for header duplication, LTO-preparation mode, and optional exit-count checking.

Important symbols/configuration:
- CLI flags: `DefaultRotationThreshold`, `PrepareForLTOOption`, `EnableLoopHeaderDuplicationAtMinSize`.
- `LoopRotatePass` constructor carries `EnableHeaderDuplication`, `PrepareForLTO`, and `CheckExitCount`.
- `printPipeline()` prints these settings in angle-bracket form.
- `run()` computes a duplication threshold: default header-size threshold if duplication is allowed under size/vectorization policy, otherwise `0`.

Dependencies:
- Relies on `LoopRotationUtils.h`’s `LoopRotation(...)` helper plus `LoopInfo`, `TargetTransformInfo`, `AssumptionCache`, `DominatorTree`, `ScalarEvolution`, `MemorySSAUpdater`, and `SimplifyQuery`.
- Uses `hasVectorizeTransformation(&L) == TM_ForcedByUser` to keep rotation available for user-forced vectorization.

Integration role:
- Canonicalization pass in scalar loop pipelines; rotated loops are required or preferred by later passes such as vectorization and the load-elimination pass in this subset.
- Preserves the standard loop-pass analysis set and optionally MemorySSA.

Risks:
- At `minsize`, header duplication is normally disabled unless explicitly allowed or vectorization was forced by the user.
- Behavior can change under testing-only `rotation-prepare-for-lto`.
- The wrapper itself is simple, so most correctness/complexity lives in `LoopRotation(...)`, not visible here.

Study notes:
- This file is largely pass plumbing and policy.
- The threshold selection is the key visible decision: profitability/legal checks are delegated to the utility implementation.
