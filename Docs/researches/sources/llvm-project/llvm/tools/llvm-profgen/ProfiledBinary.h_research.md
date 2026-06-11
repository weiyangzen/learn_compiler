# Research: sources/llvm-project/llvm/tools/llvm-profgen/ProfiledBinary.h

Source group: `group-007212-cf57f82c7b23`
Grouped report: `Docs/researches/groups/group-007212-cf57f82c7b23_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/ProfiledBinary.h`
- Purpose: declares the binary-decoding and symbolization state used by `llvm-profgen`.
- Important symbols: `InstructionPointer`, `BinaryFunction`, `FuncRange`, `PrologEpilogTracker`, `BinarySizeContextTracker`, `MMapEvent`, and the central `ProfiledBinary` class.
- Data model: `BinaryFunctions` maps function names to possibly split address ranges; `StartAddrToFuncRangeMap` indexes range starts; `AddressToLocStackMap`, `AddressToInstSizeMap`, and `CodeAddressVec` support fast address-to-context and instruction traversal.
- Exposed queries: function/range lookup (`findFuncRange`, `getRanges`, `getBinaryFunction`), control-flow predicates (`addressIsCall`, `addressIsBranchTarget`, `rangeCrossUncondBranch`), context lookup (`getFrameLocationStack`, `getCachedFrameLocationStack`, `getExpandedContext`), probe accessors, and non-text mmap canonicalization.
- Dependencies: pulls in `CallContext.h`, DWARF, MC disassembly, pseudo-probe, object/build-ID, sample-profile, and `SampleContextTracker` types; it is effectively the ABI surface between binary decoding and profile generation.
- Integration role: generators and readers depend on this header to turn raw addresses into symbolized/probed call contexts and to inspect profiled functions.
- Risks: many getters expose mutable or pointer-backed structures with lifetime tied to the `ProfiledBinary` instance; string ownership is maintained via `NameStrings`, so callers must not outlive the binary. Address range semantics are mixed inclusive/exclusive depending on API and require care.
- Study notes: `usePseudoProbes()`, `useFSDiscriminator()`, `getTrackFuncContextSize()`, and `findPseudoProbeName()` are key feature toggles for understanding which attribution path will be active.
