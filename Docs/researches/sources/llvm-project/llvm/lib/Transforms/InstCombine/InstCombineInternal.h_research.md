# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineInternal.h

Source group: `group-006658-e2e85f75c0b9`
Grouped report: `Docs/researches/groups/group-006658-e2e85f75c0b9_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineInternal.h`
- Purpose: internal interface for `InstCombinerImpl`, the concrete InstCombine visitor/workhorse. It declares the pass entrypoints (`prepareWorklist`, `run`), almost all per-instruction `visit*` combines, and many reusable fold helpers shared across `.cpp` files.
- Important symbols:
  - `ShiftSemantics` encodes lossy/signed/unsigned reasoning for shift analysis.
  - `InstCombinerImpl` inherits both `InstCombiner` and `InstVisitor<..., Instruction*>`; return convention is central: `nullptr` means no change, same instruction means mutated in place, different instruction means replace.
  - `Negator` exposes `Negator::Negate(...)` for sinking integer negation through expression trees without increasing instruction count.
  - `CommonPointerBase` packages common-base/GEP-chain discovery for pointer-difference style transforms.
- Configuration and behavior knobs:
  - `NegatorDefaultMaxDepth`, `NegatorMaxNodesSSO` bound negation sinking search/storage.
  - `createSelectInstWithUnknownProfile` explicitly repairs/select-profile metadata when profile info exists but cannot be preserved.
  - `eraseInstFromFunction` is combiner-aware: salvages debug info, updates worklist/use counts, marks IR changed.
- Dependencies: heavily tied to LLVM IR analysis/utilities: `InstructionSimplify`, `ValueTracking`, `KnownBits`, `KnownFPClass`, `TargetFolder`, `InstructionWorklist`, `DominatorTree`, profile metadata utilities, and the base `InstCombiner`.
- Integration role: this header is the contract layer for the InstCombine implementation split across many source files; helper declarations here explain why the `.cpp` files can call into shared overflow reasoning, demanded-bits folding, select/phi sinking, pointer reasoning, and intrinsic/cast canonicalization.
- Risks:
  - The API surface is very broad; correctness depends on preserving poison/overflow/profile/debug semantics.
  - Many helpers assume contextual guarantees (`hasOneUse`, dominance, nowrap flags, exactness). Misuse would silently miscompile.
  - Several helpers mutate instructions in place and/or return replacement values, so callers must respect the return protocol.
- Study notes: read this file as an index of InstCombine capabilities. Group methods by theme: arithmetic, casts, compares, select/phi folds, memory ops, demanded-bits/FP-class, and CFG/unreachable cleanup.
