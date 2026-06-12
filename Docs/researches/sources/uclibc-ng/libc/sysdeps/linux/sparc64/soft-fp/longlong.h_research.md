# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/longlong.h

## Purpose

`longlong.h` supplies the low-level multiword integer arithmetic primitives used by the soft-fp fraction code. It is a portability layer: the same macro names expand to target-specific inline assembly when available, or to compiler/C fallbacks otherwise.

## Important APIs and Data Structures

The important APIs are macros such as `add_ssaaaa`, `sub_ddmmss`, `umul_ppmm`, `udiv_qrnnd`, `sdiv_qrnnd`, `and count_leading_zeros. The file also defines timing hints such as UDIV_TIME and type-dependent helper behavior around W_TYPE_SIZE`. No runtime structs are exported; operands are passed through macro parameters representing high and low words.

## Control Flow

Preprocessor conditionals select implementations by architecture, word size, and compiler capability. For SPARC v9 64-bit, the relevant branch provides 64-bit add/subtract with carry/borrow and multiplication using SPARC integer instructions. Generic division and normalization helpers are used where an architecture-specific primitive is not selected.

## Dependencies

The file depends on compiler-defined architecture macros, GCC inline assembly syntax, integer typedefs supplied by the including environment, and builtins such as `__builtin_clz`, `__builtin_clzl`, `or __builtin_clzll`.

## Integration Points

`op-1.h`, `op-2.h`, `and op-4.h consume these primitives for fraction addition`, `subtraction`, `multiplication`, `division`, `normalization`, `and square root algorithms. Quad wrappers indirectly depend on it through soft-fp.h and quad.h`.

## Risks

The main risks are operand constraint mistakes in inline assembly, carry propagation bugs, undefined shifts for unexpected word sizes, and architecture macro mismatches that choose the wrong primitive set.

## Test and Build Signals

Useful signals are successful SPARC64 compilation of the soft-fp objects, no inline-assembly constraint diagnostics, and arithmetic tests covering carry, borrow, wide multiply, division, and leading-zero counts at word boundaries.
