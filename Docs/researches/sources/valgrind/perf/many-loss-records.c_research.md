# Research: sources/valgrind/perf/many-loss-records.c

## Purpose

`many-loss-records.c` is a Valgrind leak checker performance regression fixture for bug #191182. It intentionally generates many distinct allocation stacks and many leak records, especially when run with high leak resolution, to expose quadratic behavior in loss-record list construction, sorting, or printing.

## Important APIs/Data Structures

- `struct Chunk`: linked allocation node containing `struct Chunk* child` and a flexible byte payload.
- `topblocks`: heap-allocated array of root pointers for allocated chunk chains.
- `call_stack(int level)`: recursively generates many distinct call sites before allocating chains at the configured depth.
- `free_chunks(struct Chunk **mem)`: recursively frees a chain and nulls the caller's pointer.
- `release(struct Chunk **mem)`: either frees a chain or intentionally loses the root pointer to create a leak.
- Global workload parameters: `stack_fan_out`, `stack_depth`, `malloc_fan`, `malloc_depth`, `malloc_data`, `free_every_n`, and `leak_every_n`.
- Statistics counters: `total_malloced`, `blocknr`, `blockfreed`, `blockleaked`, `total_stacks`, and `releaseop`.

## Control Flow

`main` computes `stack_fan_out ^ stack_depth`, allocates `topblocks` for every stack and fan allocation, then calls `call_stack(0)`. `call_stack` recurses until `level == stack_depth`; at that point it creates `malloc_fan` linked lists, each of length `malloc_depth`, records each root in `topblocks`, and releases every `free_every_n` top block.

The non-leaf path deliberately spells out repeated `call_stack(level + 1)` statements rather than using a loop. That creates separate code locations so the resulting allocations have different stack traces. `release` leaks every `leak_every_n` release by nulling the root pointer instead of freeing; otherwise it delegates to `free_chunks`.

At the end, `main` prints stack, byte, allocation, free, and leak counters.

## Dependencies

The file includes `stdlib.h`, `strings.h`, `stdio.h`, and `math.h`, although the observed implementation only needs standard allocation and I/O from libc. There are no project-local dependencies.

## Integration Points

This fixture is intended to be run under Valgrind's leak checker, with the source comment specifically calling out `--leak-resolution=high`. Its integration value is performance rather than application output: the produced leaks and distinct call stacks drive leak-record behavior inside Memcheck.

## Risks

The workload size grows exponentially with `stack_depth` and `stack_fan_out`; small parameter changes can sharply increase runtime and memory pressure. The code intentionally leaks memory by dropping roots. It also depends on repeated source-level call sites to create distinct stack traces, so refactoring the repeated calls into a loop would weaken the benchmark.

## Test/Build Signals

A standalone run prints `will generate ... different stacks`, then totals for stacks, bytes, malloced blocks, freed blocks, and leaked blocks. Under Memcheck with high leak resolution, the significant signal is leak checker runtime and the presence of many loss records.
