# Research: sources/rust/library/std/src/os/uefi/env.rs

## Purpose
Stores and exposes UEFI process-global environment pointers needed by the standard library: the System Table, Image Handle, and Boot Services availability state.

## Important APIs/Data Structures
The hidden `globals` module defines atomic `SYSTEM_TABLE`, `IMAGE_HANDLE`, and `BOOT_SERVICES_FLAG`. Public functions expose `system_table`, `image_handle`, and `boot_services`; crate-visible helpers include `init_globals`, `try_system_table`, `try_image_handle`, and `disable_boot_services`.

## Control Flow
`init_globals` uses `compare_exchange` to initialize each pointer exactly once and panics on repeated initialization. Readers load atomics with acquire ordering and wrap non-null pointers in `NonNull`. `boot_services` first checks the flag, casts the system table to `r_efi::efi::SystemTable`, reads its `boot_services` pointer, and returns `None` if unavailable or null.

## Dependencies
Depends on `crate::ffi::c_void`, `NonNull`, atomics, and `r_efi::efi::SystemTable`. Test builds import globals from `realstd::os::uefi::env::globals`.

## Integration Points
Exported through `std::os::uefi::env`. Runtime startup code must call `init_globals` before using std services that need UEFI handles, and boot-services exit code should call `disable_boot_services`.

## Risks
The core safety risk is lifetime validity of raw UEFI pointers. `init_globals` is unsafe because callers must guarantee the handles remain valid while std uses them and that Boot Services have not been exited prematurely. Atomic ordering must remain strong enough for cross-module initialization visibility.

## Test/Build Signals
The file is behind unstable `uefi_std`. Build signals include UEFI target compilation, tests that substitute `realstd` globals, and panic behavior for double initialization.
