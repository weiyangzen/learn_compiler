# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memchr-asm.S

## Purpose
Implements vectorized RISC-V `memchr` for fast builds.

## Important APIs/Data Structures
Exports `memchr` and uses `vle8ff.v`, `vmseq.vx`, `vfirst.m`, and `vl`.

## Control Flow
It exits with NULL for zero length or exhausted input, otherwise scans vector chunks until a matching byte mask has a first set lane and returns `src + lane`.

## Dependencies
Depends on vector feature macros and assembler support.

## Integration Points
Paired with `memchr.c`, which supplies the scalar C implementation when vector assembly is not selected.

## Risks
Risks are fault-first load semantics, byte masking of `c`, and correct pointer advancement by `vl`.

## Test/Build Signals
Build vector and scalar configurations. Tests should hit every byte lane, not-found, zero length, and unaligned addresses.
