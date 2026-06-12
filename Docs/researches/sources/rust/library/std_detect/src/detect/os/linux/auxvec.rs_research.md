# Research: sources/rust/library/std_detect/src/detect/os/linux/auxvec.rs

## Purpose
This file reads and parses Linux ELF auxiliary vectors for hardware capability detection.

## Important APIs/Data Structures
`AuxVec` stores `hwcap` and, on selected architectures, `hwcap2`. Constants include `AT_NULL`, `AT_HWCAP`, and conditional `AT_HWCAP2`. Helpers are `auxv`, `getauxval`, `auxv_from_file`, `auxv_from_file_bytes`, and `auxv_from_buf`.

## Control Flow
`auxv` first tries `getauxval`; if results are unavailable or all-zero, it falls back to `/proc/self/auxv`. File bytes are copied into a `usize` buffer and parsed as key/value pairs until `AT_NULL`.

## Dependencies
It depends on `libc::getauxval` or `dlsym`, `/proc/self/auxv` reading through `linux/mod.rs::read_file`, and target-specific cfgs for which auxv fields exist.

## Integration Points
Linux detectors for AArch64, ARM, MIPS, LoongArch, PowerPC, RISC-V, and s390x consume this parser. The tests module validates crate/procfs and fixture behavior.

## Risks
Zero HWCAP values are ambiguous between no features and failure. Byte parsing assumes native word size and endianness. `/proc/self/auxv` may be inaccessible in constrained environments.

## Test/Build Signals
`auxvec/tests.rs` covers getauxval/procfs consistency and fixture parsing for selected architectures.
