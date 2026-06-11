# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/UopsBenchmarkRunner.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/UopsBenchmarkRunner.cpp`
- Purpose: implements measurement collection for uop decomposition.
- Important symbols: `UopsBenchmarkRunner::runMeasurements()` reads target `PfmCountersInfo`, collects validation counters, samples each issue counter, then optionally samples `UopsCounter`, producing `BenchmarkMeasure` entries.
- Dependencies: relies on `FunctionExecutor::runAndSample`, target pfm metadata, and validation-counter plumbing from `BenchmarkRunner`.
- Integration role: concrete measurement backend selected by `ExegesisTarget` for `Benchmark::Uops`.
- Risks: result shape depends entirely on target-provided counter tables; missing counter names are skipped silently for issue counters but may make the benchmark mode unavailable earlier.
- Study notes: validation counter values are attached per measure as a `std::map<ValidationEvent, int64_t>`.
