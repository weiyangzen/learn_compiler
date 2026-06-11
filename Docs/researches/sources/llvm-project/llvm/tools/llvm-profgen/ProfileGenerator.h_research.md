# Research: sources/llvm-project/llvm/tools/llvm-profgen/ProfileGenerator.h

Source group: `group-007212-cf57f82c7b23`
Grouped report: `Docs/researches/groups/group-007212-cf57f82c7b23_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/ProfileGenerator.h`
- Purpose: declares the profile generation abstraction and the two concrete generators.
- Important symbols: `ProfileGeneratorBase` owns shared utilities and profile output state; `ProfileGenerator` handles flat profiles; `CSProfileGenerator` adds context trimming and recursion compression, plus trie-backed CS assembly.
- Key API points: `create(...)` chooses CS vs non-CS implementation; `generateProfile()` is the primary virtual entry point; static helpers `getDuplicationFactor` and `getBaseDiscriminator` centralize discriminator interpretation under `UseFSDiscriminator`.
- Template logic: `CSProfileGenerator::trimContext` truncates to the last `K` frames; `compressRecursionContext` performs in-place deduplication of adjacent repeated context sequences up to `MaxCompressionSize`.
- Dependencies: includes `CSPreInliner.h`, `PerfReader.h`, `ProfiledBinary.h`, `SampleProfWriter.h`, and `SampleContextTracker`, so the generator layer is tightly coupled to both raw trace structures and LLVM sample-profile internals.
- Integration role: this header defines the contract used by `llvm-profgen.cpp` and the cross-cutting utility surface used by `ProfiledBinary.cpp` for discriminator/context normalization.
- Risks: constructors mix `const ContextSampleCounterMap *`, moved `SampleProfileMap`, and trie initialization paths; misuse could leave state partially populated. The recursion-compression template is complex and easy to regress if altered.
- Study notes: the protected `ProfileMap`, thresholds, and `Summary` live in the base class even for CS generation, but CS first materializes data in `ContextTracker`/`FSamplesList` and only later populates `ProfileMap`.
