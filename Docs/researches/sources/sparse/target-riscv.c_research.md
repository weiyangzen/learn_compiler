# Research: sources/sparse/target-riscv.c

## Purpose
`target-riscv.c` defines RISC-V 32-bit and 64-bit target descriptors, `-march` parsing, code-model defaults, and feature predefines.

## Important APIs/Data Structures
It exports `target_riscv32` and `target_riscv64`. Feature bits such as `RISCV_MUL`, `RISCV_ATOMIC`, `RISCV_FPU`, `RISCV_ZICSR`, and `RISCV_VECTOR` are stored in static `riscv_flags`. `parse_march_riscv()` parses base ISA strings and extensions. `predefine_riscv()` emits `__riscv`, `__riscv_xlen`, feature macros, vector metadata, and code-model macros.

## Control Flow
`parse_march_riscv()` resets flags on each `-march` argument, matches a base pattern, then consumes known extensions. `init_riscv()` defaults code model to medlow or pic and falls back to descriptor flags. RISC-V32 has an extra init wrapper for fast integer ctypes.

## Dependencies
It depends on `lib.h`, `symbol.h`, `target.h`, `machine.h`, and libc string/stdio routines.

## Integration Points
The descriptors default to compressed generic RV32/RV64, little-endian, unsigned-char, and int128 on RV64. `.parse_march` plugs into target option parsing.

## Risks
Extension parsing is a single pass over the extension table and does not loop until the string is exhausted, so multiple extensions after the base can be rejected unless matched in table order exactly once. Invalid `-march` only prints a warning. Vector macros use fixed VLEN/ELEN values.

## Test/Build Signals
Signals include `-march=rv32i`, `rv64g`, and extension combinations; feature macro output; code model macro behavior under PIC; and 32/64 target switching.
