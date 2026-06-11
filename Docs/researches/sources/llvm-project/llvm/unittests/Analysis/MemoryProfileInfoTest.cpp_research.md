# Research: sources/llvm-project/llvm/unittests/Analysis/MemoryProfileInfoTest.cpp

Source group: `group-007228-0f7e6e719d23`
Grouped report: `Docs/researches/groups/group-007228-0f7e6e719d23_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/MemoryProfileInfoTest.cpp`
- Purpose: extensive unit coverage for memprof metadata construction, trimming, simplification, and callstack traversal in both IR and summary-index forms.
- Important symbols: fixture helpers `makeLLVMModule`, `makeLLVMIndex`, `findCall`; core APIs include `hasSingleAllocType`, `buildCallstackMetadata`, `CallStackTrie::addCallStack`, `buildAndAttachMIBMetadata`, `getMIBAllocType`, `getMIBStackNode`, and `CallStack<...>` traversal helpers. Custom matcher `MemprofMetadataEquals` gives structural validation of `!memprof`.
- Dependencies/configuration: uses parsed IR and summary-index assembly, gmock matchers, `llvm::memprof` enums, and the global option `MemProfKeepAllNotColdContexts`.
- Integration role: these tests pin down how allocation-context profiling is serialized into call attributes vs `!memprof` metadata, how hot is downgraded to notcold for cloning decisions, and how trimming/pruning preserves only contexts needed by downstream cloning/hinting logic.
- Risks: global option mutation (`MemProfKeepAllNotColdContexts`) must be restored carefully; metadata ordering is asserted, so internal trie canonicalization changes can break tests even if semantics stay valid.
- Study notes: the most informative cases are `PruneUnneededNotColdContexts`, `KeepUnneededNotColdContexts`, and `ReTrimMIBContext`; together they show the reduction policy from raw context sets to the minimal ambiguity-preserving representation.
