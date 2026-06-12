# Research: sources/llvm-project/openmp/runtime/src/kmp_str.h

## Purpose

`kmp_str.h` is the C-linkage declaration header for the OpenMP runtime's string utilities. It defines the public internal structs and functions used for growable buffers, file-name parsing, source-location parsing, string matching, tokenization, replacement, and numeric conversion.

## Important APIs and Data Structures

- `TOLOWER(c)` is a lightweight ASCII-only lowercase macro used by matching helpers.
- `kmp_str_buf_t` contains `str`, `size`, `used`, and `bulk[512]` for stack-first dynamic string construction.
- `__kmp_str_buf_init` initializes a `kmp_str_buf_t` to point at its internal bulk storage.
- Buffer functions manage clearing, reserving, detaching, freeing, concatenating, formatted printing, and size formatting.
- `kmp_str_fname_t` stores a duplicated original path plus `dir` and `base` components.
- `kmp_str_loc_t` stores parsed source-location data, optional filename decomposition, and ownership bulk storage.
- Matching and parsing declarations include `__kmp_str_eqf`, `__kmp_str_format`, `__kmp_str_match`, `__kmp_str_contains`, `__kmp_str_match_false`, `__kmp_str_match_true`, `__kmp_basic_str_to_int`, `__kmp_str_to_int`, `__kmp_str_to_size`, and `__kmp_str_to_uint`.

## Control Flow

Callers initialize `kmp_str_buf_t` with the macro, append or print into it, consume `buffer.str` and `buffer.used`, then either free it or detach the heap allocation for ownership transfer. Filename callers initialize a `kmp_str_fname_t` from a path, use the copied fields, and free them. Source-location callers initialize from a compiler `psource` string, optionally request filename parsing, use file/function/line/column fields, then free the location.

The header wraps declarations in `extern "C"` for C++ consumers and aliases `strdup` to `_strdup` on Windows.

## Dependencies

The header includes `<stdarg.h>`, `<string.h>`, and `kmp_os.h`. It depends on runtime integer typedefs such as `kmp_uint64` and platform macros such as `KMP_OS_WINDOWS`. Implementations are supplied by `kmp_str.cpp`.

## Integration Points

Runtime code uses this header for environment variable parsing, diagnostics, source mapping, filename comparisons, formatted strings, and reusable string buffers. Because it has C linkage and low-level dependencies, it can be included broadly in C and C++ runtime source files. The stats subsystem uses the true/false matchers for environment flags and formatting helpers for generated filenames.

## Risks

- The buffer struct exposes fields for read-only use by convention, but C callers can mutate them accidentally and violate invariants.
- `TOLOWER` is ASCII-only and not locale-aware.
- Several APIs require later free calls; missing cleanup leaks memory allocated by `__kmp_str_format`, filename parsing, or source-location parsing.
- APIs that split or tokenize strings mutate the input buffer, which must be documented at call sites.
- The header depends on `size_t` being available through included headers; include-order changes should preserve that.

## Test and Build Signals

Build signals should include C and C++ translation units on Windows and non-Windows targets. Behavioral tests should cover initialization/free lifecycle, path parsing, source-location parsing, boolean matching, string containment, tokenization, integer parsing, size parsing, and error reporting. This research pass inspected the listed source file only; no build or test command was run.
