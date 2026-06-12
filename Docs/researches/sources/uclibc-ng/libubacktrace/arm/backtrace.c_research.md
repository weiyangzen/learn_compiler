# Research: sources/uclibc-ng/libubacktrace/arm/backtrace.c

## Purpose
Implements `backtrace()` for ARM using libgcc's unwind API, including ARM-specific instruction pointer retrieval via `_Unwind_VRS_Get`.

## Important APIs/Data Structures
- Public API: `int backtrace(void **array, int size)`.
- `struct trace_arg` tracks the output array, current count, and capacity.
- In shared builds, function pointers for `_Unwind_Backtrace` and `_Unwind_VRS_Get` are resolved from `LIBGCC_S_SO` with `dlopen`/`dlsym`.
- `unwind_getgr()` and `unwind_getip()` read core register 15 and clear the Thumb bit.

## Control Flow
`backtrace()` initializes `cnt` to `-1` to skip its own frame, lazily initializes unwind symbols in shared builds, calls `unwind_backtrace()` if `size >= 1`, and returns the number of captured frames. `backtrace_helper()` stores each IP after the skipped first callback and stops when capacity is reached.

## Dependencies
Depends on `<libgcc_s.h>`, `<unwind.h>`, `<execinfo.h>`, `<dlfcn.h>`, and ARM EHABI unwind VRS definitions.

## Integration Points
Selected by `arm/Makefile.arch` as the ARM replacement for generic `backtrace.c`. Its output feeds `backtrace_symbols()` and `backtrace_symbols_fd()` consumers.

## Risks
Shared builds abort the process if `libgcc_s` or required unwind symbols are unavailable. The function pointer initialization is not synchronized for concurrent first use. `assert(unwind_getip(ctx) != NULL)` is type-odd and may not catch invalid IPs in release builds. Correct symbolization also depends on applications being built with unwind tables and often `-rdynamic`.

## Test/Build Signals
ARM runtime smoke tests should call `backtrace()` with different buffer sizes, in static and shared builds, and verify nonzero frames when compiled with unwind tables. Missing `libgcc_s` should be treated as a deployment failure.
