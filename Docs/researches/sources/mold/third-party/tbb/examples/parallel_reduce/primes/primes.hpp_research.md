# Research: sources/mold/third-party/tbb/examples/parallel_reduce/primes/primes.hpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/primes/primes.hpp`
- Purpose: Public declarations for the primes example.
- Key symbols: `NumberType`, `SerialCountPrimes`, `ParallelCountPrimes`.
- Dependencies/integration: Exposes default thread count via `utility::get_default_num_threads()`.
- Risks/study notes: Thin API header; most complexity lives in implementation.
