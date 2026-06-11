# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp

Source group: `group-006677-3b8963cdd80e`
Grouped report: `Docs/researches/groups/group-006677-3b8963cdd80e_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp`
Purpose: loop-strengthening transform that recognizes specific scalar/memory idioms and replaces loop bodies with simpler IR such as `memset`, `memcpy`, `memmove`, `strlen`/`wcslen`, CRC table lookups, `ctpop`, `ctlz`, and `cttz` based countable forms.

Important symbols/configuration:
- `LoopIdiomRecognizePass::run` is the new-PM entry and preserves `MemorySSAAnalysis` when possible.
- `LoopIdiomRecognize` owns per-loop analyses: `AA`, `DT`, `LI`, `SE`, `TLI`, `TTI`, `DL`, `ORE`, optional `MemorySSAUpdater`.
- Hidden flags gate behavior: `disable-loop-idiom-*`, `use-lir-code-size-heurs`, `loop-idiom-force-memset-pattern-intrinsic`.
- Statistics expose effect counts: `NumMemSet`, `NumMemCpy`, `NumMemMove`, `NumStrLen`, `NumShiftUntilBitTest`, `NumShiftUntilZero`.

Dependencies/integration:
- Heavy use of `ScalarEvolution` and SCEV pattern matching to prove affine add-recurrences, strides, trip counts, and loop invariance.
- Alias and memory safety are checked via `AliasAnalysis`, `MemoryLocation`, `MemorySSA`, `MustExecute`, loop safety info, and `TargetLibraryInfo`.
- Emits optimization remarks/missed remarks through `OptimizationRemarkEmitter`.
- Integrates with loop cleanup/deletion by rewriting branches/PHIs and then calling `SE->forgetLoop(CurLoop)`.

Key implementation roles:
- Countable-loop path handles store/load idioms and some CRC recognition.
- Noncountable-loop path recognizes bit tricks and string scans, often converting them into countable loops first.
- `processLoopStridedStore` and `processLoopStoreOfLoopLoad` are the core hoisting/replacement routines.
- `StrlenVerifier`, `MemmoveVerifier`, and multiple `detect*Idiom` helpers encode exact structural preconditions.

Risks:
- Correctness depends on conservative alias/SCEV reasoning; many paths intentionally return “changed” after speculative preheader expansion even if the final transform aborts.
- Negative-stride handling, poison/undef/freeze insertion, nowrap flag preservation, and atomic-memory restrictions are all subtle.
- Code size heuristics deliberately suppress some profitable-looking transforms for multi-block top-level loops under `-Os/-Oz`.
- Many transforms assume canonical loop form, single backedge, unique exits, or single-block loops; unsupported shapes silently fall back.

Study notes:
- Read in layers: `runOnLoop` dispatch, countable/noncountable families, then the specific rewrite helpers.
- The file is both a recognizer and a legality/profitability engine; remarks/debug output are useful breadcrumbs for intended invariants.
- The memory idiom path is the densest ABI-relevant area because it materializes libcalls/intrinsics and updates AA/MemorySSA metadata.
