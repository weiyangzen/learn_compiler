# Research: sources/nasm/test/aoutso.asm

## Purpose

`aoutso.asm` tests NASM's `aoutb` support for NetBSD/FreeBSD-style a.out shared libraries. It verifies exported text/data/BSS symbols, common symbols, local labels, GOT-relative addressing, PLT calls, and relocations between text, data, and BSS.

## Important APIs/Data Structures

- Exported functions: `_lrotate:function` and `_greet:function`.
- Exported data symbols: `_asmstr:data`, `_textptr:data`, `_selfptr:data`, and `_integer:data`.
- External and common symbols: `_printf`, `__GLOBAL_OFFSET_TABLE_`, and `COMMON _commvar 4`.
- Relocation operators: `wrt ..gotpc`, `wrt ..got`, `wrt ..gotoff`, `wrt ..plt`, and `wrt ..sym`.

## Control Flow

`_lrotate` builds a normal 32-bit stack frame, loads its two arguments, rotates `eax` left once per loop iteration, and returns the rotated value. `_greet` saves `ebx`, computes the GOT base through a call/pop sequence, reads and updates data through GOT/GOTOFF relocations, pushes three integer values and a format string, calls `_printf` through the PLT, restores the stack and `ebx`, then returns.

## Dependencies

The file depends on NASM's 32-bit a.out backend, shared-object relocation support, the platform linker's `-Bshareable` mode, and a C runtime providing `_printf`. It also assumes the C ABI where arguments are stack-passed and callee returns through `eax`.

## Integration Points

It pairs with `sources/nasm/test/aouttest.c`, which calls `lrotate()`, checks exported string and pointer symbols, initializes `_integer` and `_commvar`, and invokes `_greet()`. The comments document the intended manual build using `nasm -f aoutb`, `ld -Bshareable`, and a C link against the resulting shared object.

## Risks

GOT base calculation is sensitive to `$$`, local-label position, and `..gotpc` semantics. Data relocations cross section boundaries, so regressions in symbol visibility, common allocation, or `wrt ..sym` handling can break runtime pointer equality even if assembly succeeds.

## Test/Build Signals

Build signals are successful `nasm -f aoutb aoutso.asm`, link as `aoutso.so`, then successful C link and execution. Runtime output should show the expected rotation values, `hello, world`, the integer sequence `1234`, `1235`, `4321`, and matching function/self pointer comparisons.
