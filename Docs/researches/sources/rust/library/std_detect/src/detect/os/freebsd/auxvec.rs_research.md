# Research: sources/rust/library/std_detect/src/detect/os/freebsd/auxvec.rs

## Purpose
This file reads FreeBSD ELF auxiliary vector hardware capability fields for runtime feature detection.

## Important APIs/Data Structures
`AuxVec` stores `hwcap` and `hwcap2`. `auxv` calls `archauxv` for `libc::AT_HWCAP` and `libc::AT_HWCAP2`. `archauxv` wraps `libc::elf_aux_info`.

## Control Flow
`auxv` reads both values and returns `Ok(AuxVec)` if either is nonzero, otherwise `Err(())`. `archauxv` initializes the output to zero and leaves zero as the fallback on `elf_aux_info` failure.

## Dependencies
It depends on FreeBSD `libc::elf_aux_info` and `libc` auxv constants.

## Integration Points
FreeBSD ARM and PowerPC detectors consume `AuxVec`. AArch64 currently delegates to system-register detection instead.

## Risks
Zero can mean either no features or failure, so the wrapper conservatively treats all-zero as an error. Incorrect output length or libc support would disable detection.

## Test/Build Signals
Target builds and runtime auxv availability validate this module.
