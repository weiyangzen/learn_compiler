# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memset.S

## Purpose
Implements RISC-V `memset` with size, vector, and scalar word-table paths.

## Important APIs/Data Structures
Exports `memset`. Defines table sizes, move/store macros, byte-splat register choice, and uses vector stores or scalar unrolled jump tables depending on feature macros.

## Control Flow
Size mode stores bytes in a loop. Vector mode broadcasts the byte and stores vector chunks. Scalar speed mode handles small counts with a byte table, aligns the pointer, splats the byte across a register, writes unrolled word tables, then fills residual bytes.

## Dependencies
Includes `sys/asm.h` and depends on `__riscv_zilsd`, `__riscv_zba`, `__riscv_zbkb`, `__riscv_vector`, `__riscv_abi_rve`, and optimization macros.

## Integration Points
Provides the machine `memset` selected by RISC-V `Makefile.inc`.

## Risks
Risks are table-offset correctness, compressed-instruction assumptions avoided by `norvc`, Zilsd even-register constraints, and preserving the original return pointer.

## Test/Build Signals
Build many ISA feature combinations. Tests should cover all lengths 0..table sizes, unaligned starts, all byte values, and large aligned fills.
