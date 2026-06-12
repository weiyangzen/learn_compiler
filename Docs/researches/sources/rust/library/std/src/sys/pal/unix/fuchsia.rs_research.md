# Research: sources/rust/library/std/src/sys/pal/unix/fuchsia.rs

## Purpose
This file declares Fuchsia Zircon and fdio ABI types, constants, external functions, and a safe handle wrapper used by the Unix PAL on Fuchsia.

## Important APIs and Data Structures
Definitions include `zx_time_t`, `ZX_TIME_INFINITE`, `zx_handle_t`, `Handle`, `zx_futex_t`, signal constants, `zx_info_process_t`, `fdio_spawn_action_t`, spawn flags, action constants, and `zx_status_t` error constants. `zx_cvt` converts negative Zircon status values into `io::Error`.

## Control Flow
`Handle::drop` closes the raw handle and panics if closing fails. `zx_cvt` attempts to convert an input into `zx_status_t`; negative values become raw OS errors, nonnegative values are returned unchanged, and conversion failure becomes `last_os_error`.

## Dependencies
The file depends on `libc::size_t`, `crate::ffi`, and `crate::io`.

## Integration Points
Fuchsia process, futex, signal, handle, and spawn code use these definitions. `unix/futex.rs` uses the Zircon futex functions under `target_os = "fuchsia"`.

## Risks
ABI declarations must match Zircon/fdio exactly. `Handle::drop` panics on close failure, which is strict for a destructor. Status-to-IO error mapping uses raw negative codes, so consumers must understand Fuchsia error encoding.

## Test and Build Signals
No direct tests exist. Fuchsia target builds and process/futex runtime tests provide validation.
