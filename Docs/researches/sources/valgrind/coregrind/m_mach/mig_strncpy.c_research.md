# Research: sources/valgrind/coregrind/m_mach/mig_strncpy.c

## Purpose

`mig_strncpy.c` reimplements Darwin MIG bounded string copy helpers used by Mach interface code. It provides predictable null termination and optional zero fill without relying on libSystem.

## Important APIs and Data Structures

- `mig_strncpy(char *dest, const char *src, int len)` copies at most `len` bytes and ensures the destination is null-terminated.
- `mig_strncpy_zerofill(char *dest, const char *src, int len)` performs the same bounded copy and fills remaining destination bytes with zero when the source is shorter than the destination.

## Control Flow

Both functions first compute `src_len` by scanning to the source terminator. If `len` is greater than `src_len`, they copy the whole string; `mig_strncpy` writes one terminator and returns the copied length including that terminator, while `mig_strncpy_zerofill` zero-fills through `len` and returns `len`. If truncation is needed, both copy `len` bytes, overwrite the last copied byte with `'\0'`, and return `len`.

## Dependencies

The file is Darwin-only and includes `<mach/mig_errors.h>`, though the visible functions do not use error constants. It otherwise has no Valgrind-core dependencies.

## Integration Points

MIG-generated or MIG-compatible Mach code can link against these helpers when Valgrind provides its own Mach support instead of using libSystem's implementation.

## Risks

The functions assume `len > 0`; if called with zero, the truncation path writes `dest[-1]`. They also assume `src` is a valid null-terminated string and `dest` has at least `len` bytes. Behavior must match MIG expectations exactly because callers may depend on return values including the terminator or full zero-fill length.

## Test and Build Signals

Signals include Darwin builds linking MIG users successfully and unit-style checks for exact-length, shorter-than-buffer, longer-than-buffer, and zero-fill cases. Defensive tests should confirm callers never pass `len <= 0`.
