# Research: sources/rust/library/std_detect/src/detect/os/linux/riscv.rs

## Purpose
This file implements Linux RISC-V runtime feature detection using auxv, `riscv_hwprobe`, and `prctl` vector-state queries.

## Important APIs/Data Structures
It defines the C-compatible `riscv_hwprobe` pair structure, syscall number, hwprobe keys, extension masks, misaligned-memory constants, and RISC-V vector `prctl` constants. It returns `cache::Initializer` and then calls `imply_features`.

## Control Flow
Detection starts with auxv single-letter extensions, then queries `riscv_hwprobe` for base behavior, scalar/vector misaligned performance, and many multi-letter extensions. Vector features are enabled only if current vector state is on, or auxv says vector is available when `prctl` fails. Finally the target base ISA bit is set and implication closure is applied.

## Dependencies
It depends on Linux auxv, `libc::syscall`, `libc::prctl`, the shared bit helper, RISC-V implication logic in `os/riscv.rs`, `Feature`, and `cache`.

## Integration Points
`linux/mod.rs` selects this module on RISC-V Linux/Android. Its result feeds the shared cache used by `is_riscv_feature_detected!`.

## Risks
Kernel support varies by version; unsupported hwprobe keys are marked by key `-1`. Vector availability is per-thread state, so the process-wide cache assumes representative current status. Auxv read is expected to succeed and panics if it does not.

## Test/Build Signals
RISC-V implication tests validate dependency closure; runtime Linux target execution validates syscall and auxv behavior.
