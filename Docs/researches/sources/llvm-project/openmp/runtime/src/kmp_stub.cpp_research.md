# Research: sources/llvm-project/openmp/runtime/src/kmp_stub.cpp

## Purpose

`kmp_stub.cpp` implements sequential stub versions of user-callable OpenMP and KMP runtime APIs. It provides enough symbols for programs linked without the full threaded runtime to call common control, timing, affinity, and memory APIs while preserving single-threaded behavior.

## Important APIs and Data Structures

- `__kmps_init()` lazily initializes stub state, keeps version strings linked, and initializes Windows timing frequency.
- Public OpenMP control stubs include `omp_set_num_threads`, `omp_set_dynamic`, `omp_set_nested`, `omp_set_max_active_levels`, `omp_set_schedule`, `omp_get_ancestor_thread_num`, and `omp_get_team_size`.
- KMP control stubs include stack size, blocktime, library mode, defaults, dispatch buffer count, and affinity mask functions.
- Memory functions include `kmp_malloc`, `kmp_aligned_malloc`, `kmp_calloc`, `kmp_realloc`, `kmp_free`, `omp_alloc`, `omp_aligned_alloc`, `omp_calloc`, `omp_aligned_calloc`, `omp_realloc`, and `omp_free`.
- Static state variables store blocktime, dynamic mode, library mode, nested mode, stack size, schedule kind, and schedule modifier.
- Timing functions `__kmps_get_wtime` and `__kmps_get_wtick` use `QueryPerformanceCounter`/`GetSystemTimeAdjustment` on Windows and `gettimeofday` on non-Windows.
- Windows-only definitions provide OpenMP 5.0 allocator and memory-space handle constants.

## Control Flow

Most exported functions start with the `i` macro, which calls `__kmps_init()`. Initialization runs once using a static `initialized` flag. Setter functions update file-static state, while getter functions return that state. Functions that are meaningless in a sequential stub either do nothing or return single-thread defaults, such as ancestor thread zero at level zero, team size one at level zero, `proc_bind_false`, null dynamic-private pointers, or zero sizes.

Allocation APIs delegate directly to platform allocators: Windows uses aligned allocation family calls, while non-Windows uses `malloc`, `calloc`, `realloc`, `free`, and `posix_memalign` for aligned allocation. Timing APIs return wall-clock seconds and nominal tick resolution.

## Dependencies

The file includes `omp.h` before `kmp.h`, then `kmp_stub.h`. It depends on `KMP_DEFAULT_STKSIZE`, version string symbols, public OpenMP types, `kmp_proc_bind_t`, `proc_bind_false`, allocator handle types, and OS macros. Platform dependencies are `<windows.h>` on Windows and `<sys/time.h>` on non-Windows, plus C allocation and errno headers.

## Integration Points

The stubs satisfy public OpenMP and KMP symbols when the full runtime is not used. The `#define` remapping near the top maps public names to `ompc_*`/`kmpc_*` forms expected by this runtime build mode. Applications linked against the stub can still call timing and memory routines, set/get selected ICV-like controls, and compile OpenMP API references, but actual parallel execution is not provided.

## Risks

- This file intentionally does not implement threading semantics; callers expecting full runtime behavior will get sequential defaults.
- `__kmps_init()` is protected only by a static integer and is not a robust multithreaded initialization primitive, though the stub is intended for sequential use.
- Non-Windows `omp_aligned_calloc` zeroes only `size` bytes after allocating `nmemb * size`, which is a correctness risk for callers expecting full calloc semantics.
- `posix_memalign` alignment validity is delegated to libc; invalid alignment returns `EINVAL`.
- Many functions ignore arguments, which is correct for stubs but can hide misuse in tests if the full runtime is expected.
- Timing uses `gettimeofday` on non-Windows, which is wall-clock time and not monotonic.

## Test and Build Signals

Build signals should include Windows and non-Windows stub builds, public `omp.h` compatibility, and symbol export/link tests for applications that call OpenMP APIs without full runtime initialization. Behavioral tests should verify stored getter/setter state, single-thread defaults, allocation/free compatibility, aligned allocation failure behavior, wall-time monotonic expectations where applicable, and memory zeroing for calloc APIs. This research pass inspected the listed source file only; no build or test command was run.
