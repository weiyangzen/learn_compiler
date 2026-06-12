# Research: sources/rust/library/std_detect/src/detect/os/linux/mod.rs

## Purpose
This module provides Linux/Android runtime feature-detection backend selection and a low-level file reader used for `/proc/self/auxv`.

## Important APIs/Data Structures
It defines `read_file(&str) -> Result<Vec<u8>, String>` using `libc::open`, `read`, and `close`, declares `mod auxvec`, and uses `cfg_select!` to re-export architecture-specific `detect_features`.

## Control Flow
`read_file` null-terminates the path, opens it, repeatedly reserves capacity and reads into spare buffer space, then returns bytes or an error string. Compile-time cfg selects AArch64, ARM, RISC-V, MIPS, PowerPC, LoongArch, s390x, or a default empty detector.

## Dependencies
It depends on `alloc::vec::Vec`, `alloc::format`, `libc`, architecture submodules, and `cache` for fallback.

## Integration Points
`detect/mod.rs` selects this module for Linux and Android. `auxvec.rs` uses `read_file` for procfs fallback.

## Risks
Manual file reading uses unsafe `set_len` after `read`; correctness depends on `read` byte counts. Missing procfs or unsupported architecture returns no detected runtime features.

## Test/Build Signals
Linux cross-target builds and auxv tests validate module selection and file reading.
