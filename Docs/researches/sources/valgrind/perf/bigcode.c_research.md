# Research: sources/valgrind/perf/bigcode.c

## Purpose
This artificial benchmark stresses Valgrind translation speed by executing many distinct copies of the same function body. Native execution time should be similar between modes, but Valgrind should spend more time translating when the executable code footprint is larger.

## Important APIs/Data Structures
`FN_SIZE` reserves 1280 bytes per copied function body, large enough for `f()` and possible literal pools. `N_LOOPS` is 20000 and `RATIO` is 4, controlling the default amount of dynamic work and code-size ratio.

`f(int x, int y)` is the copied function. It loops 5000 times and uses a fall-through `switch (x % 8)` to create branchy integer code. `main()` allocates executable writable memory with `mmap()` from `tests/sys_mman.h`, copies bytes from `f` into repeated slots with `memcpy()`, casts those slots back to function pointers, and calls four copied functions per loop iteration.

For MIPS and nanoMIPS, the file flushes the instruction cache after writing code using `syscall(__NR_cacheflush, ..., ICACHE)` or `__builtin___clear_cache()`.

## Control Flow
With no command-line argument, the benchmark uses "mode 1": `n_fns = N_LOOPS / RATIO` and `n_reps = RATIO`, so less code is executed repeatedly. With an argument, it uses more distinct code: argument `0` selects exactly `N_LOOPS` function copies, and a positive argument multiplies `N_LOOPS` by that value; `n_reps` becomes one.

After printing the selected copy and repetition counts, `main()` maps `FN_SIZE * n_fns` bytes with read, write, and execute permissions. It copies the compiled `f()` body into each slot. The execution phase loops over repetitions and function-copy indexes in groups of four, casts each slot to `int (*)(int,int)`, accumulates four sums, prints a dot every 1000 indexes, then prints the final combined result.

## Dependencies
The file includes `<stdio.h>`, `<string.h>`, `<stdlib.h>`, `<assert.h>`, optional MIPS cache headers, and `tests/sys_mman.h`. It depends on executable anonymous mappings and on the copied machine code being safely callable from the mapped region. It uses architecture-specific cache maintenance on MIPS-family targets.

## Integration Points
`bigcode` is listed in `sources/valgrind/perf/Makefile.am` as a `check_PROGRAMS` target. The surrounding performance descriptors `bigcode1.vgperf` and `bigcode2.vgperf` run the benchmark in different code-footprint modes. The source comments document Valgrind self-modifying-code settings, noting that the `.vgperf` files specify the historical `--smc-check=stack` behavior for comparable results.

## Risks
The benchmark is intentionally non-portable: copying compiled function bytes only works reliably on architectures and compiler outputs where `FN_SIZE` covers all required code and literal data and where the copied function is position-independent enough to run. The source comment says the test works on some architectures by accident. W+X mappings may be blocked by hardened systems. The mode-2 print label says `mode 1`, which is misleading but part of the existing output.

## Test/Build Signals
A successful run prints the selected copy count, progress dots, and a final `result = ...` line. Performance comparisons should show larger Valgrind overhead for more distinct copied code. Build failures often point to `mmap` compatibility, execute permissions, or architecture-specific cache-flush availability.
