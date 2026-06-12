# Research: sources/llvm-project/openmp/runtime/src/kmp_safe_c_api.h

## Purpose

`kmp_safe_c_api.h` centralizes OpenMP runtime wrappers for C library calls that are considered unsafe or platform-sensitive. On Windows MSVC-compatible builds it maps string, memory, formatted-output, scanning, and stack-allocation operations to safer CRT variants such as `memcpy_s`, `sprintf_s`, `sscanf_s`, `strcpy_s`, `strncpy_s`, `strncat_s`, `vsnprintf_s`, and `_alloca`. On non-Windows builds it preserves the existing standard C APIs behind the same `KMP_*` names.

The header gives runtime code one include-level abstraction for these calls so source files can use `KMP_MEMCPY_S`, `KMP_STRCPY_S`, `KMP_STRLEN`, and related names without scattering OS-specific preprocessor logic through the runtime.

## Important APIs and Data Structures

- `KMP_ALLOCA` selects `_alloca`, `__builtin_alloca`, or `alloca` depending on platform.
- `KMP_MEMCPY_S`, `KMP_SNPRINTF`, `KMP_SSCANF`, `KMP_STRCPY_S`, `KMP_STRNCPY_S`, `KMP_STRNCAT_S`, and `KMP_VSNPRINTF` are compatibility macros for safer API names on Windows and standard functions elsewhere.
- `KMP_MEMCPY`, `KMP_STRNCPY`, and `KMP_STRLEN` provide shorter wrappers for cases where the destination or string bound may not be known by the caller.
- `RSIZE_MAX_STR` is a Windows-only fallback maximum string size of 4 KB used when `KMP_STRLEN` cannot infer an array size.
- `kmp_get_rmax_t<T>` is a Windows-only type trait that chooses `sizeof(T)` for array arguments and `RSIZE_MAX_STR` for non-array arguments. `KMP_STRLEN(str)` uses it with `decltype(str)` to bound `strnlen_s`.
- `__kmp_strncpy_truncate(char *buffer, size_t buf_size, char const *src, size_t src_size)` copies at most `buf_size - 1` bytes from `src` and explicitly terminates `buffer`.

## Control Flow

Compilation first selects the Windows/MSVC-compatible branch when both `KMP_OS_WINDOWS` and `KMP_MSVC_COMPAT` are true. That branch defines the safer CRT mappings, the bounded `KMP_STRLEN` machinery, and a truncating `KMP_VSNPRINTF` wrapper using `_TRUNCATE`.

All other builds use the non-Windows branch. That branch maps the same macro names to conventional C calls. NetBSD is special-cased to use `__builtin_alloca`; other non-Windows builds use `alloca`.

At runtime there is only one inline function with real logic: `__kmp_strncpy_truncate`. It clamps `src_size` to one byte less than the destination buffer size when needed, performs the copy through `KMP_STRNCPY_S`, and writes a trailing NUL at the chosen end position.

## Dependencies

This header includes `kmp_platform.h` for the platform macros that choose the implementation branch. It includes `<type_traits>` for the Windows-only `std::is_array` trait and `<string.h>` for the C memory and string functions used by the macros.

The concrete functions referenced by the macros depend on the target C runtime: Microsoft secure CRT functions and `_alloca` for Windows MSVC-compatible builds, and standard C/POSIX-style functions such as `memcpy`, `snprintf`, `sscanf`, `strcpy`, `strncpy`, `strncat`, `vsnprintf`, `strlen`, and `alloca` elsewhere.

## Integration Points

The file is meant to be included by runtime headers or source files that need portable string and memory operations. It is especially important for code shared between Windows and non-Windows OpenMP runtime builds, because callers can pass buffer sizes to the `*_S` macro forms while still compiling on platforms where the underlying libc has no Annex K-style secure functions.

`__kmp_strncpy_truncate` is the only reusable helper function exported by the header. It integrates with callers that want truncation semantics rather than raw `strncpy` behavior, ensuring NUL termination after the copy.

The header also integrates with build-policy enforcement around banned C APIs. The initial comment notes that not every unsafe call is handled yet, so this file is the intended maintenance point for future replacements.

## Risks

- The non-Windows `*_S` macros ignore destination buffer sizes and call traditional C APIs. That preserves portability but does not provide the same runtime checking as Windows secure CRT builds.
- `__kmp_strncpy_truncate` assumes `buf_size` is nonzero. If a caller passes zero, the `buf_size - 1` expression underflows and the final terminator write is invalid.
- `KMP_MEMCPY(dst, src, cnt)` maps to `memcpy_s(dst, cnt, src, cnt)` on Windows, which treats `cnt` as both destination size and copy count. That is only appropriate when the destination is known to be at least `cnt` bytes.
- `KMP_STRLEN` uses compile-time array detection on Windows. Pointer arguments fall back to `RSIZE_MAX_STR`, so very long valid strings may be measured only up to that limit.
- Macro wrappers can hide differences in return values and error handling between secure CRT functions and standard C functions. Callers that inspect return values need to account for platform-specific semantics.
- The header depends on platform macros being defined before inclusion. Incorrect or missing `KMP_OS_WINDOWS`, `KMP_MSVC_COMPAT`, or `KMP_OS_NETBSD` values would select the wrong API mapping.

## Test and Build Signals

Useful build signals include compiling runtime code that includes this header on Windows MSVC-compatible builds, NetBSD builds, and ordinary non-Windows builds. Those configurations exercise all preprocessor branches and ensure the selected allocation and string APIs are declared by the active toolchain.

Useful correctness signals include targeted tests or assertions for `__kmp_strncpy_truncate` with shorter-than-buffer strings, exactly-full strings, overlong strings, and one-byte buffers. Windows builds should also cover `KMP_STRLEN` on both character arrays and pointers to verify the `kmp_get_rmax_t` behavior.

For this research pass, no build or test command was run; the file was inspected directly.
