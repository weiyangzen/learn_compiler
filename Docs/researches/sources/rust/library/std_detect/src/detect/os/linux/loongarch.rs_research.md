# Research: sources/rust/library/std_detect/src/detect/os/linux/loongarch.rs

## Purpose
This file implements LoongArch runtime feature detection on Linux using both `cpucfg` inline assembly and auxv HWCAP bits.

## Important APIs/Data Structures
It reads `cpucfg1`, `cpucfg2`, and `cpucfg3` via `asm!`, then combines those with `auxvec::AuxVec` fields. Features include `_32s`, `frecipe`, `div32`, LAM/SCQ/LD-SEQ-SA, floating-point, LSX/LASX, LBT, LVZ, and UAL.

## Control Flow
The detector first sets cpucfg-only features. If auxv is available, it additionally sets OS-enabled features and returns; otherwise it returns only cpucfg-derived bits.

## Dependencies
It depends on inline assembly, Linux auxv, `bit::test`, `Feature`, and `cache`.

## Integration Points
`linux/mod.rs` selects this module for LoongArch targets.

## Risks
Some features require both CPU support and OS HWCAP exposure; reporting cpucfg-only features must not imply OS support for stateful extensions.

## Test/Build Signals
LoongArch Linux target builds and runtime execution validate assembly and auxv mapping.
