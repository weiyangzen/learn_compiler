# Research: sources/valgrind/perf/sarp.c

## Purpose

`sarp.c` is a stack-permission stress test for Memcheck's `set_address_range_perms` path, referred to by the source comment as `sarp`. It repeatedly calls a function that allocates a moderately large stack array, mirroring workloads where instrumented runtime is dominated by frequent stack-frame permission updates.

## Important APIs/Data Structures

- `f(int i)`: marked `__attribute__((noinline))`, allocates `char big_array[500]`, writes selected offsets, asserts pointer-distance behavior, and returns `big_array[i]`.
- `main(void)`: loops `REPS` times, calls `f(i & 0xff)`, accumulates a sum, and returns a value designed to prevent complete optimization.
- `REPS`: workload constant set to `1000*1000*10`.
- `struct timespec req`: initialized but unused because the `nanosleep` call is commented out.

## Control Flow

`main` initializes a sum and a `timespec`, then enters a ten-million-iteration loop. Every iteration calls `f` with the low eight bits of the loop counter. `f` writes four positions in its local stack array and validates a pointer subtraction with `assert`; this keeps the stack allocation and selected accesses visible to the compiler. The final return compares the accumulated sum with `0xdeadbeef`, making the loop result observable.

## Dependencies

The file includes `assert.h` and `time.h`. Runtime dependencies are minimal: assertion support and ordinary C execution. The noinline attribute is GCC/Clang-style and is important to preserve the intended benchmark shape.

## Integration Points

This is a standalone Valgrind performance benchmark. It is most relevant when run under Memcheck versions or configurations where stack address-range permission changes are expensive. It has no stdout output; timing and exit status are the main integration signals.

## Risks

The benchmark relies on compiler behavior. Aggressive optimization, unsupported `noinline` syntax, or disabled assertions may change the stack allocation/access pattern. The indexed read `big_array[i]` covers offsets `0..255`; many positions are intentionally not initialized in the C source, which can interact with memory-checking diagnostics. The optional native-runtime delay is commented out, so very fast native runs can distort slowdown ratios.

## Test/Build Signals

A successful normal run exits `0` or `1` depending on the unlikely sum comparison, with no output. The useful signal is elapsed time under Valgrind versus native. Compilation should preserve the `noinline` attribute for representative results.
