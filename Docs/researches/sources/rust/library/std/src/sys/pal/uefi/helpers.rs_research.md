# Research: sources/rust/library/std/src/sys/pal/uefi/helpers.rs

## Purpose
This file centralizes UEFI helper utilities for handles, protocols, device paths, events, service bindings, UEFI strings, IP address conversion, and variable-sized UEFI buffers. It keeps firmware-facing resource-management patterns out of higher-level code.

## Important APIs and Data Structures
Important functions include `locate_handles`, `open_protocol`, `image_handle_protocol`, `device_path_to_text`, `runtime_services`, `os_string_from_raw`, `os_string_to_raw`, `open_shell`, `get_device_path_from_map`, `ipv4_to_r_efi`, and `ipv4_from_r_efi`. Important types include `OwnedDevicePath`, `BorrowedDevicePath`, `DevicePathIterator`, `DevicePathNode`, `OwnedProtocol<T>`, `OwnedTable<T>`, `ServiceProtocol`, `OwnedEvent`, and `UefiBox<T>`.

## Control Flow
Handle/protocol helpers locate UEFI handles by GUID, open protocols using `OPEN_PROTOCOL_GET_PROTOCOL`, and cache recently valid protocol handles in atomics for faster repeated lookup. Device-path helpers convert between text and binary device paths, free firmware-allocated buffers when BootServices are available, and expose iterators over device-path nodes. `OwnedProtocol` installs a Rust-owned protocol on a new handle and uninstalls it on drop. `ServiceProtocol` finds a service binding protocol, creates child handles, and can later destroy them. `OwnedEvent` creates and closes UEFI events. `UefiBox<file::Info>` manages 8-byte-aligned, variable-sized file info buffers and can resize to hold a new file name.

## Dependencies
The file depends heavily on `r_efi` protocol and EFI definitions, `crate::os::uefi::env::boot_services`, UEFI string extension traits, `Vec`, `Box`, `Layout`, `NonNull`, atomics, `Path`, and `WStrUnits`.

## Integration Points
UEFI filesystem, networking, shell integration, runtime services, and platform initialization use this module. `uefi/mod.rs` uses `OwnedEvent` for ExitBootServices handling, and `system_time.rs` uses `runtime_services`.

## Risks
Most operations cross the firmware FFI boundary and depend on exact ownership rules. BootServices can disappear after ExitBootServices, so drop implementations intentionally skip cleanup when BootServices are unavailable, potentially leaking firmware resources by design. Cached protocol handles may become invalid if firmware state changes unexpectedly. Varargs protocol installation uses transmute until upstream ABI support is available. Device-path iteration trusts node lengths from firmware memory.

## Test and Build Signals
There are no direct tests for this file. Indirect signals come from UEFI filesystem/network/shell tests, UEFI target builds, and the UEFI time tests that rely on `runtime_services`.
