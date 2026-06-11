# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/StraightLineStrengthReduce.cpp

Source group: `group-006685-b3b2c609d841`
Grouped report: `Docs/researches/groups/group-006685-b3b2c609d841_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/StraightLineStrengthReduce.cpp`
- Purpose: implements straight-line strength reduction (SLSR), rewriting arithmetic/GEP expressions in non-loop straight-line code to reuse dominating equivalent computations.
- Important symbols/config:
  - Candidate model: `StraightLineStrengthReduce::Candidate` with `Kind` (`Add`, `Mul`, `GEP`) and `DKind` (`IndexDelta`, `BaseDelta`, `StrideDelta`).
  - Core flow: `allocateCandidatesAndFindBasis*`, `setBasisAndDeltaFor`, `searchFrom`, `compressPath`, `rewriteCandidate`, `emitBump`, `runOnFunction`.
  - Support state: `CandidateDict`, `SCEVToInsts`, `DependencyGraph`, `RewriteCandidates`, `SortedCandidateInsts`.
  - Debug/testing: `StraightLineStrengthReduceCounter`, `EnablePoisonReuseGuard`.
- Dependencies: deeply tied to `ScalarEvolution`, `DominatorTree`, `TargetTransformInfo`, `DataLayout`, `ValueTracking`, and GEP/addressing-mode legality.
- Integration role:
  - Scans dominator-tree order so bases are seen before derived candidates.
  - Builds candidate relations by matching forms like `B + i*S`, `(B + i)*S`, `&B[i*S]`.
  - Chooses an immediate dominating basis, computes a reusable delta, topologically orders rewrites by dependency, rewrites users, then deletes dead old instructions.
- Risks:
  - Correctness depends on SCEV faithfully modeling reusable expressions; poison reuse is explicitly guarded via `SE->canReuseInstruction`.
  - Profitability is heuristic and local; `Mul` only supports index-delta rewrites because other deltas are often not worthwhile.
  - Typed/index-width issues for GEPs are carefully handled with sign-extend/truncate, implying easy room for subtle bugs.
  - This pass preserves CFG and major analyses, so any bad rewrite risks latent value/poison bugs rather than structural failures.
- Study notes:
  - The main abstraction is “candidate + basis + delta”; most code exists to classify candidates and pick a safe/profitable basis.
  - `compressPath` is a useful optimization detail: it shortens rewrite chains to improve ILP and avoid building unnecessary dependency ladders.
