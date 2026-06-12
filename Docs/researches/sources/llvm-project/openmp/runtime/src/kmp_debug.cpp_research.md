# Research: sources/llvm-project/openmp/runtime/src/kmp_debug.cpp

## Purpose

`kmp_debug.cpp` implements runtime debug output, assertion failure handling, and debug-buffer dumping for the OpenMP runtime. It provides the function bodies behind the assertion and trace macros declared in `kmp_debug.h`.

## Important APIs/Data Structures

The file defines `__kmp_debug_printf_stdout` under `KMP_DEBUG`, always defines `__kmp_debug_printf`, defines `__kmp_debug_assert` under `KMP_USE_ASSERT`, and defines `__kmp_dump_debug_buffer`. It uses global debug-buffer state such as `__kmp_debug_buffer`, `__kmp_debug_count`, `__kmp_debug_buf_lines`, `__kmp_debug_buf_chars`, output streams `kmp_out`/`kmp_err`, and the bootstrap stdio lock `__kmp_stdio_lock`.

## Control Flow

Debug printing wraps varargs and forwards to `__kmp_vprintf` on stdout or stderr runtime streams. Assertion handling normalizes the file name to a basename, optionally prints a debug assertion line under `KMP_DEBUG`, optionally breaks, stalls, or forces a segmentation fault based on assertion mode macros, then reports a fatal runtime error through `__kmp_fatal`.

Debug-buffer dumping starts at the current circular-buffer entry, locks stdio, walks every fixed-width buffer line once, fixes missing trailing newlines in-place, prints non-empty entries with an index, clears the first character so the line is not printed again, wraps at the end of the buffer, and unlocks stdio.

## Dependencies

The file includes `kmp.h`, `kmp_debug.h`, `kmp_i18n.h`, and `kmp_io.h`. It depends on runtime formatted I/O, i18n messages, fatal error reporting, bootstrap locks, debug-buffer globals, platform-specific `DebugBreak` on Windows, and compile-time macros `KMP_DEBUG`, `KMP_USE_ASSERT`, `USE_ASSERT_BREAK`, `USE_ASSERT_STALL`, and `USE_ASSERT_SEG`.

## Integration Points

`kmp_debug.h` macros call these functions from across the runtime. `KMP_ASSERT` and `KMP_DEBUG_ASSERT` expand to `__kmp_debug_assert` depending on build configuration, while `KA_TRACE`/`KB_TRACE` and related macros route trace messages through `__kmp_debug_printf`. The debug-buffer dumper can be used by failure paths or diagnostic workflows that accumulate runtime trace lines.

## Risks

`__kmp_dump_debug_buffer` mutates the debug buffer while printing and assumes fixed global buffer dimensions are valid. Assertion behavior differs substantially by build flags: release builds with assertions hide the original condition string, debug builds print it, and optional break/stall/segfault behavior changes failure mode. Fatal assertion reporting strips directory paths, which improves readability but can make duplicate filenames ambiguous.

## Test/Build Signals

Build signals should cover `KMP_DEBUG` and `KMP_USE_ASSERT` combinations, including Windows-only break support where applicable. Tests or diagnostic runs should verify assertion messages for null and path-qualified filenames, fatal assertion behavior, stdout/stderr trace routing, circular debug-buffer wraparound, newline repair, and one-time dumping semantics.
