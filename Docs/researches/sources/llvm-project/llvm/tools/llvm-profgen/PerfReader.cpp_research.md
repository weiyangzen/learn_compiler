# Research: sources/llvm-project/llvm/tools/llvm-profgen/PerfReader.cpp

Source group: `group-007211-a499e8d7df24`
Grouped report: `Docs/researches/groups/group-007211-a499e8d7df24_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/PerfReader.cpp`
Purpose: implements perf-trace ingestion, mmap-based load-address tracking, hybrid stack+LBR unwinding, unsymbolized profile I/O, and ETM trace decoding for `llvm-profgen`.

Important symbols/configuration:
- CLI options: `SkipSymbolization`, `ShowMmapEvents`, `UseOffset`, `UseLoadableSegmentAsBase`, `IgnoreStackSamples`, `ShowDetailedWarning`, `CSProfMaxUnsymbolizedCtxDepth`, `TimeProfGen`.
- `VirtualUnwinder` methods implement the core CSSPGO reconstruction:
  - `unwindCall`, `unwindLinear`, `unwindReturn`, `unwindBranch`
  - `collectSamplesFromFrameTrie`
  - `recordBranchCount`
  - `unwind`
- Reader factory and parsing:
  - `PerfReaderBase::create`
  - `PerfScriptReader::convertPerfDataToTrace`
  - `checkPerfScriptType`, `extractLBRStack`, `extractCallstack`, `extractMMapEventForBinary`
  - `HybridPerfReader::parseSample`, `LBRPerfReader::parseSample`
  - `UnsymbolizedProfileReader::{readSampleCounters,readUnsymbolizedProfile}`
  - `ETMReader::parseETMTraces`
- Validation/reporting helpers:
  - `warnTruncatedStack`, `warnInvalidRange`, `warnIfBranchTargetMismatch`
  - `parseDataAccessPerfTraces` for vtable/type-profile-like data accesses.

Dependencies:
- Consumes `ProfiledBinary`, `ProfileGenerator`, `Options`, `ErrorHandling`, `ETMTraceDecoder`, symbolization support, timers, process execution, filesystem/temp-file helpers, regex, and perf external tool invocation.

Integration role:
- This is the ingestion boundary between raw runtime traces (`perf.data`, perf script, unsymbolized intermediate text, ETM bitstreams) and profgen’s internal `ContextSampleCounterMap`.
- It also emits the unsymbolized intermediate form used when symbolization is skipped or deferred.

Risks:
- Parsing relies on perf-script textual formats and regexes; format drift or malformed traces can break ingestion.
- Address canonicalization and mmap handling are critical; wrong base selection corrupts all downstream profiling.
- Hybrid unwinding contains many heuristics for prolog/epilog, external frames, invalid ranges, and inline-context splitting.
- `convertPerfDataToTrace` shells out to `perf`; environment/tool availability is required.
- Unsymbolized profiles depend on `UseOffset`/base-address conventions matching between writer and reader.

Study notes:
- The most important conceptual split is:
  - LBR-only => range/branch aggregation without context.
  - hybrid stack+LBR => `VirtualUnwinder` reconstructs context-sensitive counts.
- Warnings emitted here are quality signals for eventual profile trustworthiness.
- ETM support is separate and context-insensitive in this file.
