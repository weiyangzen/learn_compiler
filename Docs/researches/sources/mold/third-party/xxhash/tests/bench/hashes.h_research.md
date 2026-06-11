# Research: sources/mold/third-party/xxhash/tests/bench/hashes.h

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/bench/hashes.h`
Purpose: benchmark candidate registry plus thin wrappers around xxHash functions. Important symbols: `XXH32_wrapper`, `XXH64_wrapper`, `xxh3_wrapper`, `XXH128_wrapper`, `hashCandidates[]`, `NB_HASHES`; defines `XXH_INLINE_ALL` so benchmark binary compiles hash code inline from headers. Dependencies: `xxhash.h` and `bhDisplay.h`. Integration role: enumerates what the benchmark program measures. Risks/study notes: `XXH128_wrapper()` returns only `.low64`, acceptable for timing but not semantic equivalence; hardware-support extension points exist but are empty in this view.
