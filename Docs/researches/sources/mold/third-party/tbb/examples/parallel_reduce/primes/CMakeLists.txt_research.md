# Research: sources/mold/third-party/tbb/examples/parallel_reduce/primes/CMakeLists.txt

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/primes/CMakeLists.txt`
- Purpose: Builds the `primes` example and run/perf targets.
- Key symbols/configuration: Sources `main.cpp`, `primes.cpp`; perf args include `silent auto 1000000000 1000 20`.
- Dependencies/integration: Standard oneTBB example build wiring.
- Risks/study notes: Nothing unusual beyond CLI-dependent perf target setup.
