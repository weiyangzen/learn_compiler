# Research: sources/valgrind/perf/memrw.c

## Purpose

`memrw.c` simulates an application repeatedly reading and writing a configurable memory working set. Its source comment says it was used to tune Helgrind's EvM data structure. The model is intentionally simple: one worker thread, one execution context for accesses, and a concentrated block-based working set.

## Important APIs/Data Structures

- `main(int argc, char *argv[])`: parses workload options, allocates memory blocks, starts the worker thread, joins it, and frees memory for each repeat.
- `memrw_fn(void *v)`: worker routine that loops over the working set and performs deterministic reads and writes.
- Global configuration:
  - `sz_b`: block size, default `1 MB`.
  - `nr_b`: total number of allocated blocks, default `10`.
  - `nr_b_ws`: number of blocks in the working set, default `10`.
  - `nr_loops`: number of read/write loops over the working set, default `3`.
  - `nr_repeat`: number of allocate/use/free cycles, default `1`.
  - `nr_thr`: thread count variable, currently hardcoded to `1`.
- `t_b`: heap array of pointers to allocated blocks.

## Control Flow

`main` parses options in flag/value pairs: `-b`, `-t`, `-w`, `-l`, `-r`, and `-v`. It clamps `nr_b_ws` to `nr_b`, prints the total and working-set memory sizes, and repeats the workload `nr_repeat` times.

For each repeat, it allocates `nr_b` zeroed blocks with `calloc`, starts one pthread running `memrw_fn`, waits for it with `pthread_join`, then frees all blocks and the pointer table. The worker iterates `nr_loops` times over the first `nr_b_ws` blocks. Within each block, bytes at offsets divisible by five are written, while the others are read and compared with the previous byte to update a small state variable.

## Dependencies

The file defines `_GNU_SOURCE` and includes `string.h`, `pthread.h`, `stdlib.h`, `stdio.h`, `unistd.h`, and `sys/types.h`. It depends on POSIX threads, libc allocation, string comparison, integer parsing, and formatted output.

## Integration Points

This benchmark is a standalone executable for Valgrind performance experiments, especially Helgrind. Its command-line parameters allow benchmark harnesses to scale total memory, working set size, loops, and repetition without changing the source.

## Risks

Argument parsing assumes every flag has a following value; malformed invocations can read beyond `argv`. Allocation failures are reported with `perror` but execution continues, so later dereferences may crash if memory is exhausted. Despite the thread API, the workload uses only one worker thread, so it is not representative of real data-race-heavy workloads.

## Test/Build Signals

A successful run prints total memory, working set, allocation, thread start/join, and memory-free messages. It should compile with pthread support, typically requiring `-pthread`. Larger `-b`, `-t`, `-w`, or `-l` values should visibly increase instrumented runtime.
