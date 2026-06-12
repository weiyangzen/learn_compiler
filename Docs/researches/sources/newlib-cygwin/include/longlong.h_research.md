# Research: sources/newlib-cygwin/include/longlong.h

## Purpose

`longlong.h` supplies mixed word-size arithmetic primitives for GNU runtime and toolchain code. It defines portable and target-optimized macros for double-word addition, subtraction, multiplication, division, and bit scanning, with architecture-specific inline assembly where available and C fallbacks otherwise.

## Important APIs/Data Structures

Callers must provide or accept defaults for `UWtype`, `UHWtype`, `UDWtype`, `W_TYPE_SIZE`, and integer aliases such as `UQItype`, `USItype`, and `UDItype`. The key arithmetic macros are `add_ssaaaa`, `sub_ddmmss`, `umul_ppmm`, `__umulsidi3`, `udiv_qrnnd`, `sdiv_qrnnd`, `count_leading_zeros`, and `count_trailing_zeros`. Helper macros include `__BITS4`, `__ll_B`, `__ll_lowpart`, `__ll_highpart`, `UDIV_NEEDS_NORMALIZATION`, and `COUNT_LEADING_ZEROS_0`. The fallback leading-zero code uses the external `__clz_tab[256]`.

## Control Flow

Preprocessor flow selects an implementation by compiler, `NO_ASM`, architecture macro, and `W_TYPE_SIZE`. If GCC inline assembly is enabled, target sections provide specialized instruction sequences for architectures such as Alpha, ARM, x86, x86-64, IA-64, MIPS, PowerPC, SH, SPARC, VAX, Xtensa, and others. After target sections, generic fallbacks define any missing add/subtract, multiply, division, leading-zero, and trailing-zero operations.

## Dependencies

The header depends on compiler target macros, inline assembly syntax, and caller-provided integer type definitions. Some paths use compiler builtins such as `__builtin_clz`, `__builtin_ctz`, and `__builtin_umulsidi3`; others reference helper routines such as `__udiv_qrnnd`, `__udiv_w_sdiv`, or `__stormy16_count_leading_zeros`. C fallback division depends on normalized divisors and the `__clz_tab` table.

## Integration Points

This file is included by low-level arithmetic implementations in glibc, libgcc-style code, and GNU multiprecision routines that need fast word-pair operations without exposing target assembly at each call site. The macros form a contract between portable multiword algorithms and target-specific instruction selection.

## Risks

The macros assume exact preconditions, especially that the high numerator word is less than the denominator for `udiv_qrnnd`. Some count-zero operations are undefined for zero unless `COUNT_LEADING_ZEROS_0` is provided. Inline assembly constraints are highly target-specific and can break under compiler changes, C++ quirks, or unusual ABI modes. Multi-statement macros can evaluate operands in ways that require side-effect-free arguments unless documented otherwise.

## Test/Build Signals

Build signals include successful compilation across representative architectures with and without `NO_ASM`. Runtime signals include matching add/subtract carry behavior against wider reference arithmetic, correct high/low multiply products, quotient/remainder identity for division, correct normalization behavior when `UDIV_NEEDS_NORMALIZATION` is set, and bit-count results matching compiler builtins or known tables.
