# Research: sources/rust/library/std/src/sys/pal/uefi/mod.rs

## Purpose
This file is the UEFI platform facade. It initializes UEFI global handles, registers an ExitBootServices event, exposes unsupported-operation errors, and implements abort/cleanup behavior.

## Important APIs and Data Structures
It exports `helpers` and `system_time`, includes tests under `#[cfg(test)]`, and defines a static `EXIT_BOOT_SERVICE_EVENT`. Key functions are unsafe `init`, unsafe `cleanup`, `unsupported`, `unsupported_err`, `abort_internal`, and the `exit_boot_service_handler`.

## Control Flow
`init` asserts `argc == 2`, extracts image handle and system table from `argv`, initializes UEFI globals, creates an ExitBootServices event, and stores it atomically. `cleanup` swaps out and drops the stored event. `abort_internal` closes the event if present, tries to call UEFI `BootServices.exit` with `Status::ABORTED`, then falls back to `core::intrinsics::abort`. The event handler disables access to BootServices.

## Dependencies
The file depends on `crate::os::uefi::env`, `r_efi`, `helpers::OwnedEvent`, `NonNull`, atomics, and `crate::io`.

## Integration Points
All UEFI-specific standard library behavior relies on this initialization to make image handle, system table, BootServices, and RuntimeServices discoverable. The ExitBootServices event protects later code from using unavailable BootServices.

## Risks
The initializer has a strict argv contract; malformed loader input panics or aborts. Event creation failure aborts. `abort_internal` consumes the stored event via `from_raw`, so incorrect atomic event ownership would double-close or leak events.

## Test and Build Signals
The file includes a test module, but most behavior depends on UEFI firmware runtime. Build success checks the facade and helper type signatures.
