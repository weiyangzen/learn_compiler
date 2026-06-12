# Research: sources/uclibc-ng/libubacktrace/backtrace.c

## Purpose
Generic uClibc implementation of `backtrace()` using `_Unwind_Backtrace` and `_Unwind_GetIP`.

## Important APIs/Data Structures
- Public API: `int backtrace(void **array, int size)`.
- `struct trace_arg` carries the output frame array, count, and max size.
- Shared builds lazily bind `_Unwind_Backtrace` and `_Unwind_GetIP` from `LIBGCC_S_SO`; static builds use direct symbols.

## Control Flow
`backtrace()` initializes a trace argument with `cnt = -1`, initializes libgcc unwind pointers if needed, and invokes the unwinder. `backtrace_helper()` skips the first frame, stores instruction pointers until `size` frames are reached, and returns `_URC_END_OF_STACK` or `_URC_NO_REASON`.

## Dependencies
Depends on libgcc unwinding, `<execinfo.h>`, `<unwind.h>`, `<dlfcn.h>`, and stdlib/assert/stdio.

## Integration Points
Built as the generic shared backtrace source unless an architecture-specific `backtrace.c` is supplied. `backtracesyms.c` and `backtracesymsfd.c` convert the returned addresses to printable forms.

## Risks
The shared lazy initialization is not thread-safe. Missing `libgcc_s` aborts the process instead of returning an error. The first-frame skip assumes unwind callback order. Useful output depends on unwind tables and dynamic symbols in the target program.

## Test/Build Signals
Validate with static and shared builds, `size` values of 0/1/N, and binaries compiled with `-fasynchronous-unwind-tables`. Confirm the generic implementation is excluded when arch-specific replacement sources exist.
