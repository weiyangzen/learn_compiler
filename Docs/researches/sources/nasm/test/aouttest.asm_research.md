# Research: sources/nasm/test/aouttest.asm

## Purpose

`aouttest.asm` is a 32-bit a.out object-format regression test. It validates exported text, data, and BSS symbols; non-global symbols; common allocation; NASM local labels; external calls; and relocations between text, data, and BSS.

## Important APIs/Data Structures

- Test metadata declares unoptimized and optimized NASM runs: `-O0 -faout` and `-Ox -faout`.
- Exported symbols include `_lrotate`, `_greet`, `_asmstr`, `_textptr`, `_selfptr`, and `_integer`.
- `_commvar` is declared as a 4-byte common symbol and `_printf` is imported.
- Sections `.text`, `.data`, and `.bss` hold functions, strings/pointers, and integer storage.

## Control Flow

`_lrotate` accepts `(long x, int num)`, loads `x` into `eax`, loops on `ecx`, and rotates once per iteration using a NASM local label. `_greet` reads `_integer`, increments it into local BSS storage, pushes `_commvar`, the local integer through `localptr`, `_integer`, and `_printfstr`, calls `_printf`, removes four stack arguments, and returns.

## Dependencies

The file depends on the NASM a.out backend, 32-bit x86 C calling conventions, linker support for a.out relocation records, and a C library symbol named `_printf`.

## Integration Points

It is designed to link with `sources/nasm/test/aouttest.c`, whose declarations omit the leading underscore used by the object format. The C file initializes the exported BSS/common variables and checks that `_textptr` points at `_greet` and `_selfptr` points at itself.

## Risks

The test is sensitive to symbol decoration, object-format differences, and platforms where a.out or leading-underscore C linkage is unavailable. Optimizer changes can also affect immediate relocation form selection or local-label fixups.

## Test/Build Signals

The embedded `;Testname` lines expect object output `aouttest.o` with clean stdout/stderr for both optimization modes. A full runtime signal, on an a.out-capable toolchain, is successful linking with `aouttest.c` and output matching the expected rotations, string, integer values, and pointer equality checks.
