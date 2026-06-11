# Research: sources/perfetto/src/protozero/filtering/string_filter_benchmark.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/string_filter_benchmark.cc`
- Purpose: micro/meso benchmarks for string filtering on atrace string corpora with different policies, match rates, and semantic-type masks.
- Important helpers: `LoadTraceStrings` reads pre-extracted trace strings; `Benchmark` installs `state.range(0)` copies of given rules, clones input storage per iteration, and records time per string/redaction.
- Coverage: plain vs atrace-gated redact rules, repeated-search redaction, rare/common/spammy patterns, and semantic-type matching/no-match/both-match cases.
- Dependencies: benchmark library, test-data locator, scoped file I/O, `StringFilter`.
- Integration role: isolates regex/string-filter cost from full message filtering.
- Risks: benchmarks mutate copied storage every iteration and include regex-engine behavior; they are workload-specific to the included atrace text file.
- Study notes: semantic-type benchmarks make mask behavior concrete; using `Unspecified()` by default is intentional because benchmark strings are typically treated as untyped.
