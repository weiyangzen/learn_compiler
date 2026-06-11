# Research: sources/mold/third-party/tbb/examples/parallel_reduce/primes/primes.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/primes/primes.cpp`
- Purpose: Implements a segmented sieve with both serial and `parallel_reduce` execution.
- Key symbols: `Multiples`, `SieveRange`, `Sieve`, `SerialCountPrimes`, `ParallelCountPrimes`.
- Dependencies/integration: Uses oneTBB `parallel_reduce`, `simple_partitioner`, and `global_control`; `Multiples` encapsulates base-prime generation and per-window striking state.
- Risks/study notes: The parallel algorithm depends on lazy left-to-right splitting semantics and `Multiples::move()` to carry striker state across joins; that is clever but subtle and worth tracing carefully when validating correctness.
