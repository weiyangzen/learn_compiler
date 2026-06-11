# Research: sources/llvm-project/llvm/tools/llvm-profdata/llvm-profdata.cpp

Source group: `group-007211-a499e8d7df24`
Grouped report: `Docs/researches/groups/group-007211-a499e8d7df24_research.md`

## `sources/llvm-project/llvm/tools/llvm-profdata/llvm-profdata.cpp`
Purpose: monolithic CLI entrypoint for `llvm-profdata`, implementing `show`, `merge`, `overlap`, and `order` subcommands over instrumentation, sample, and MemProf profile formats.

Important symbols/configuration:
- Global `cl::SubCommand` and many `cl::opt` declarations define nearly all CLI behavior, including profile kind/format selection, remapping, correlation, concurrency, filtering, and output formatting.
- Error/reporting helpers: `warn`, `exitWithError`, `handleMergeWriterError`.
- Merge pipeline: `WeightedFile`, `WriterContext`, `loadInput`, `mergeWriterContexts`, `mergeInstrProfile`, `mergeSampleProfile`, `supplementInstrProfile`.
- Filtering/remapping: `SymbolRemapper`, `filterFunctions`.
- Overlap analysis: `overlapInstrProfile`, `SampleOverlapAggregator`, `MatchStep`, `SampleOverlapStats`.
- Show pipeline: `showInstrProfile`, `showSampleProfile`, `showMemProfProfile`, `showDebugInfoCorrelation`.
- Ordering pipeline: `order_main` builds a temporal-profile-based function order using `BalancedPartitioning`.

Dependencies:
- Heavy use of LLVM profile libraries: `InstrProfReader/Writer`, `SampleProfileReader/Writer`, MemProf readers/builders, `InstrProfCorrelator`, `ProfileSummaryBuilder`.
- Uses `vfs::getRealFileSystem`, `ThreadPool`, `HTTPClient`/`DebuginfodFetcher`, `Regex`, `MD5`, `yaml::Output`, and object build-id helpers.
- Depends on sample profile layout enums and discriminator controls from `SampleProf`/`Support/Discriminator`.

Integration role:
- This is the top-level tool binary for profile inspection/transformation. It bridges on-disk profile formats, symbol/debug correlation, summary generation, and output serialization.
- It also contains format-conversion and hybrid workflows, e.g. supplementing instrumentation profiles with sample profiles, or converting sample profile layout.

Risks:
- Very large single translation unit; behavior is spread across globals and long functions, making option interaction fragile.
- Merge behavior is sensitive to profile-kind mismatches, correlation mode exclusivity, and deferred error handling semantics.
- Parallel merge shares global options and merges per-thread `WriterContext`s; correctness relies on careful locking and `InstrProfWriter` merge semantics.
- Regex-based function filtering mutates global filter strings for MSVC escaping, which is surprising stateful behavior.
- Some code paths intentionally warn instead of fail, depending on `FailureMode`; callers must understand partial-success outputs.

Study notes:
- Read by subcommand: merge, overlap, show, order.
- The most reusable internal abstractions are `WriterContext`, `SampleOverlapAggregator`, and `SymbolRemapper`.
- Pay attention to how profile summaries drive thresholds in overlap/hotness/supplement flows.
- Temporal profile support appears in both merge/show/order paths.
