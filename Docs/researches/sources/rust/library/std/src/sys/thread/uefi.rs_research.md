# Research: sources/rust/library/std/src/sys/thread/uefi.rs

## Purpose
`thread/uefi.rs` provides limited thread-adjacent support for UEFI. It exposes available parallelism and sleep, while actual thread spawning/yield/name functionality is supplied by unsupported stubs in `thread/mod.rs`.

## Important APIs/Data Structures
- `available_parallelism() -> io::Result<NonZero<usize>>`.
- `sleep(dur: Duration)`.
- Uses `NonNull` when interacting with UEFI boot/runtime services as needed by the implementation.

## Control Flow
Available parallelism reports the UEFI-supported processor count or a conservative value depending on service availability. Sleep delegates to UEFI timing services or stalls for the requested duration.

## Dependencies
- `crate::io`, `NonZero`, `NonNull`, and `Duration`.
- UEFI platform services reachable through the surrounding sys layer.

## Integration Points
- Selected by `thread/mod.rs` for `target_os = "uefi"` for `available_parallelism` and `sleep`.
- Thread creation and yielding come from `unsupported.rs` for UEFI.

## Risks
- UEFI is not a normal multitasking OS; sleep and CPU-count semantics may be firmware-dependent.
- Long sleeps may interact poorly with boot services availability.

## Test/Build Signals
- UEFI builds should verify no pthread or OS-thread symbols are required.
- Firmware/emulator tests should cover sleep duration and reported parallelism.
