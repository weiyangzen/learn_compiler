# Research: sources/llvm-project/llvm/unittests/Analysis/VectorUtilsTest.cpp

Source group: `group-007230-3c860c1e9d1a`
Grouped report: `Docs/researches/groups/group-007230-3c860c1e9d1a_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/VectorUtilsTest.cpp`
- Purpose: verifies vector-analysis helpers from `VectorUtils.h`, especially splat detection, shuffle-mask transforms, demanded-elements analysis, and vector-function-shape (`VFShape`) metadata rules.
- Important symbols: `VectorUtilsTest` parses IR and binds `%A`; `BasicTest` builds IR programmatically with `IRBuilder<NoFolder>`. Core APIs under test are `isSplatValue`, `narrowShuffleMaskElts`, `widenShuffleMaskElts`, `getShuffleMaskWithWidestElts`, `getShuffleDemandedElts`, `getHorizDemandedEltsForFirstOperand`, `getSplatIndex`, `getSplatValue`, `VFShape::get`, `updateParam`, and `hasValidParameterList`.
- Dependencies: `VectorUtils`, `ValueTracking`, `AsmParser`, `IRBuilder`, `NoFolder`, `inst_iterator`, and GTest.
- Integration role: protects vector combine/legalization logic that depends on recognizing splats and legal shuffle regroupings, and protects vector-function ABI shape construction used by vectorization infrastructure.
- Risks/limits visible in tests: `FIXME`/`TODO` markers show known gaps around constant-mask splats with `undef` and `getSplatValue` for nonzero inserted lanes. `VFShape` validation encodes strict invariants for OpenMP linear parameters and global predicate uniqueness.
- Study notes: the file splits cleanly into two themes: shuffle/splat reasoning first, then `VFShape` API validation. The latter is useful if studying LLVM’s vector function ABI modeling rather than IR transforms themselves.
