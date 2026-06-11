# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Legality.cpp

Source group: `group-006699-2d1d9ebd02ee`
Grouped report: `Docs/researches/groups/group-006699-2d1d9ebd02ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Legality.cpp`
- Purpose: decides whether a bundle should be widened, packed, or reused from existing vectors, and records why.
- Important symbols: `LegalityAnalysis::notVectorizableBasedOnOpcodesAndTypes` enforces opcode/type/flag/consecutiveness constraints; `getHowToCollectValues` inspects `InstrMaps` for reuse opportunities; `canVectorize` returns `Widen`, `Pack`, `DiamondReuse`, `DiamondReuseWithShuffle`, or `DiamondReuseMultiInput`; `clear` resets scheduler/maps.
- Dependencies/configuration: uses SandboxIR type helpers (`Utils`, `VecUtils`), `Scheduler::trySchedule`, `ScalarEvolution`, `DataLayout`, and `InstrMaps` for existing vector provenance.
- Integration role: this is the policy gate in front of `BottomUpVec`; it determines whether recursion can widen through operands or must materialize packs/shuffles.
- Risks/study notes: many opcodes are still `Unimplemented` or `Infeasible`; flags must match exactly today; select conditions must lane-match; load/store legality currently depends on simple consecutiveness plus scheduler feasibility.
