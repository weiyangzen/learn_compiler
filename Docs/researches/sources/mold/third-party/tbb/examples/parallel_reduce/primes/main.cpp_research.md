# Research: sources/mold/third-party/tbb/examples/parallel_reduce/primes/main.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/primes/main.cpp`
- Purpose: CLI front end for serial or parallel prime counting.
- Key symbols/configuration: `RunOptions`, `ParseCommandLine`, nested loops over thread counts and repeat count.
- Dependencies/integration: Dispatches to `SerialCountPrimes` or `ParallelCountPrimes` from `primes.cpp`, uses TBB tick timing and shared CLI parsing.
- Risks/study notes: Thread range default includes `0`, where `0` means serial mode; output is repeated per repetition, so silent mode matters for perf runs.
