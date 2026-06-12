# Research: sources/rust/library/std/src/sys/alloc/uefi.rs

## Purpose
Implements `System` allocation for UEFI using boot services and `r_efi_alloc`.

## Important APIs/Data Structures
Implements `alloc` and `dealloc` for `System`. It uses an `OnceLock<u32>` to cache the loaded image memory type, obtained from `EFI_LOADED_IMAGE_PROTOCOL`.

## Control Flow
`alloc` returns null if boot services are unavailable. Otherwise it obtains the system table, initializes/caches the memory type from the loaded image protocol, and calls `r_efi_alloc::raw::alloc`. `dealloc` is a no-op once boot services are gone; otherwise it calls the raw deallocator.

## Dependencies
Depends on UEFI environment helpers, `r_efi`, `r_efi_alloc`, `OnceLock`, and Rust allocation traits.

## Integration Points
Selected by `sys/alloc/mod.rs` for `target_os = "uefi"`. It integrates with UEFI env/image-handle state from `crate::os::uefi::env`.

## Risks
Allocation is unavailable after boot services exit. The loaded image protocol unwrap assumes every loaded image supports it. Memory type selection must match UEFI expectations.

## Test/Build Signals
Build signal is UEFI cfg and availability of r-efi crates. Runtime tests require a UEFI environment to check allocation before and after boot service availability.
