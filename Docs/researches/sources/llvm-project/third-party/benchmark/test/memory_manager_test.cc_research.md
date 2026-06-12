# Research: sources/llvm-project/third-party/benchmark/test/memory_manager_test.cc

## Purpose
This output test verifies custom `benchmark::MemoryManager` integration and memory metrics in reporter output.

## Important APIs/Data Structures
`TestMemoryManager` overrides `Start()` and `Stop(Result&)`, setting `num_allocs` to 42 and `max_bytes_used` to 42000. The test registers `BM_empty` and expected console, JSON, and CSV cases.

## Control Flow
`main()` creates the memory manager, registers it, runs all output tests, and unregisters it. Expected JSON output includes `allocs_per_iter` and `max_bytes_used`.

## Dependencies
It depends on `benchmark/benchmark.h`, internal `check.h`, `output_test.h`, and `std::unique_ptr`.

## Integration Points
It exercises the global memory-manager hook and reporter serialization of memory fields.

## Risks
The fake manager returns fixed values, so it verifies plumbing rather than real allocation accounting. Forgetting to unregister would leak global state into later tests.

## Test/Build Signals
CMake registers `memory_manager_test` as an output test with `--benchmark_min_time=0.01s`.
