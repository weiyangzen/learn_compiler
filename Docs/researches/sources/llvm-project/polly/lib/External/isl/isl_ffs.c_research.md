# Research: sources/llvm-project/polly/lib/External/isl/isl_ffs.c

## Purpose

`isl_ffs.c` provides an `isl_ffs()` fallback implementation for platforms that lack `ffs` and `__builtin_ffs` but provide Microsoft's `_BitScanForward` intrinsic.

## Important APIs and Data Structures

- Conditional API: `int isl_ffs(int i)`.
- Configuration macros: `HAVE_DECL_FFS`, `HAVE_DECL___BUILTIN_FFS`, and `HAVE_DECL__BITSCANFORWARD`.
- Uses `_BitScanForward()` from `<intrin.h>` when the fallback is enabled.

## Control Flow

When the compile-time feature checks select this file's implementation, `isl_ffs()` casts the input to an unsigned mask, calls `_BitScanForward()`, and returns `index + 1` for nonzero input or `0` for zero input. This matches the standard `ffs` convention of one-based bit positions.

## Dependencies

The file depends on `isl_config.h` for feature detection and `<intrin.h>` for `_BitScanForward` on supported compilers/platforms.

## Integration Points

This fallback supports ISL code that needs first-set-bit behavior across platforms. Other configurations likely use system `ffs` or compiler builtins instead.

## Risks

The code is only compiled for a narrow feature combination, so coverage may be platform-specific. The cast to `unsigned long` must match `_BitScanForward` expectations on the target. Signed negative inputs follow two's-complement bit interpretation through the mask.

## Test and Build Signals

Build signals include successful compilation on Windows-like environments with `_BitScanForward` and no duplicate `isl_ffs` symbol when system/builtin variants exist. Runtime signals include `isl_ffs(0) == 0`, one-based positions for positive powers of two, and expected low-bit results for values with multiple bits set.
