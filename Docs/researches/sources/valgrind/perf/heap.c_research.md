# Research: sources/valgrind/perf/heap.c

## Purpose

`heap.c` is a compact heap allocator stress benchmark. It creates high-frequency malloc/free traffic across a large live pointer table, cycling allocation sizes through small buckets. It is useful for measuring Valgrind overhead on allocator interception, heap metadata handling, and optional partially-defined-byte tracking.

## Important APIs/Data Structures

- `main(int argc, char* argv[])`: initializes the pointer table, runs the allocation churn loop, frees remaining live blocks, and prints phase markers.
- `arr[NLIVE]`: global array of one million `char*` slots representing the live allocation set.
- `NLIVE`: number of concurrently tracked slots, default `1000000`.
- `NITERS`: number of allocation/free iterations, default `3,000,000`.
- Optional `pdb` command-line value: when positive, controls the stride used to create partially defined bytes in newly allocated blocks.

## Control Flow

The program parses `argv[1]` with `atoi` if present, using it as the partially-defined-byte stride. It initializes all entries in `arr` to `NULL`, then enters a loop for `NITERS`. The loop advances a circular index, frees any existing block at that slot, allocates `nbytes`, optionally applies bytewise `&=` operations at every `pdb` stride, and cycles `nbytes` through `0, 8, 16, 24, 32`.

After the churn loop, it frees every remaining non-null pointer and prints `done`.

## Dependencies

The source includes `stdio.h` and `stdlib.h`. It depends on libc `malloc`, `free`, `atoi`, and `printf`. There are no project-local dependencies.

## Integration Points

This is a standalone benchmark in the Valgrind `perf` set. Benchmark harnesses can use the `initialising`, `running`, and `done` stdout lines as coarse progress markers. Passing a positive numeric argument changes the workload from pure allocation churn to a mixed allocation and undefined-value propagation workload.

## Risks

When `pdb > 0`, the program reads from freshly allocated memory with `arr[j][jpdb] &= ...`; under memory-checking tools this intentionally creates or preserves undefined-byte behavior. The benchmark does not check allocation failure, so a failed `malloc` followed by `pdb` writes would crash. The zero-byte allocation case relies on implementation behavior and allocator normalization, which is intentional for stressing small-size buckets.

## Test/Build Signals

A normal run prints `initialising`, `running`, and `done` and exits `0`. The file should compile as plain C with standard libc. Under Memcheck, runs with a positive argument should produce extra undefined-byte tracking pressure compared with the default run.
