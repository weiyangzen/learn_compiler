# Research: sources/llvm-project/openmp/libompd/gdb-plugin/ompd/ompd_callbacks.py

## Purpose

This module implements the Python side of OMPD callback operations that require GDB access to the target process. `ompdModule.c` imports this module during `call_ompd_initialize()` and calls these functions from C callback shims for printing, symbol lookup, memory reads, string reads, and thread-context resolution.

## Important APIs/Data Structures

- `_print(str)` sends output through `gdb.execute('printf ...')`.
- `_sym_addr(thread_id, symbol_name)` optionally switches GDB threads, then evaluates `&symbol_name`.
- `_read_string(addr)` reads a target C string via `gdb.Value.string()`.
- `_read(addr, nbytes)` builds a `bytearray` from target memory at `addr`.
- `_thread_context(kind, thread_id)` parses `info threads` to map pthread or LWP ids to GDB thread numbers.
- `_test_threads()` is an exploratory helper for thread output parsing.

## Control Flow

The C extension calls into these functions through Python reflection. `_sym_addr` switches to a requested thread if `thread_id >= 0` before resolving the symbol. `_read` casts the numeric address to `unsigned char *`, indexes `nbytes`, and returns a Python `bytearray` to C. `_thread_context` runs `info threads`, selects a regular expression based on id kind, scans each line, and returns the GDB thread number parsed from columns `line[2:6]`; `-1` signals no match.

## Dependencies

- GDB Python API for command execution, expression parsing, and target-memory string conversion.
- Python `re`, `traceback`, and `sys`.
- `ompdModule.c` callback shims `_print`, `_sym_addr`, `_read`, `_read_string`, and `_thread_context`.

## Integration Points

`ompdModule.c` installs these functions into the `ompd_callbacks_t` table it passes to the loaded OMPD library. The OMPD backend in `omp-debug.cpp` depends on these callbacks indirectly through `TValue` and `OMPD_CALLBACK` helpers to resolve target symbols, read runtime structures, and translate target data into host values.

## Risks

- `_print` interpolates arbitrary text into a GDB `printf` command without escaping quotes or percent-like syntax beyond the fixed `%s` format.
- `_thread_context` depends on GDB `info threads` textual formatting and fixed columns for thread numbers, which is fragile across GDB versions and platforms.
- `_read` and `_read_string` use broad or commented-out exception handling; read failures can produce partially initialized locals or propagate unexpectedly.
- `_sym_addr` switches debugger threads as a side effect and does not restore the previous selection.
- Thread kind handling only distinguishes `0` as pthread and all other values as LWP, while the C shim validates only `0` and `1`.

## Test/Build Signals

There are no standalone tests in this file. Correctness is observed through successful `ompd init`, successful OMPD API calls from the Python commands, and C-extension errors such as callback failures or `ompd_rc_unavailable` when `_thread_context` returns `-1`.
