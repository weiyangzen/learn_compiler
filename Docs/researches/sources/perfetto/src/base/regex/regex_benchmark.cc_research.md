# Research: sources/perfetto/src/base/regex/regex_benchmark.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/regex/regex_benchmark.cc`
- Purpose: microbenchmarks comparing regex backends across compile/match/replace scenarios.
- Important symbols: templated benchmarks for `PartialMatch`, `FullMatch`, grouped matches, `GlobalReplace`, long-input scan, and compile cost.
- Dependencies: Google Benchmark, public regex API plus direct backend headers, optional RE2/PCRE2 build flags.
- Integration role: performance comparison harness for backend selection or regression tracking.
- Risks: benchmarks are synthetic and backend-specific setup cost is inside/outside loops depending on case; no correctness checking beyond `PERFETTO_CHECK(re.ok())`.
- Study notes: std backend is always benchmarked; RE2/PCRE2 cases compile conditionally.
