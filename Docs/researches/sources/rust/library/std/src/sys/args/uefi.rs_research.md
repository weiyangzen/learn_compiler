# Research: sources/rust/library/std/src/sys/args/uefi.rs

## Purpose
Parses UEFI loaded-image command-line options into Rust command-line arguments.

## Important APIs/Data Structures
Re-exports common `Args`, defines `args()`, and internal `parse_lp_cmd_line(&[u16]) -> Option<Vec<OsString>>` implementing UEFI Shell parsing rules.

## Control Flow
`args` obtains `EFI_LOADED_IMAGE_PROTOCOL`, validates load option size and alignment, slices UTF-16 code units, and parses them. On invalid load options it falls back to current executable as argv[0]. The parser treats argv[0] specially, supports quotes, spaces, caret escaping inside quotes, null termination, and invalid UTF-16 rejection.

## Dependencies
Depends on `r_efi::protocols::loaded_image`, UEFI helpers, `current_exe`, UTF-16 decoding, and common `Args`.

## Integration Points
Selected by `args/mod.rs` for UEFI and shares loaded-image protocol assumptions with UEFI allocation.

## Risks
Invalid UTF-16, missing executable name, misaligned load options, or non-UTF-16 sizes all trigger fallback. Correctness depends on UEFI Shell specification details.

## Test/Build Signals
Build signal is UEFI cfg and r-efi protocol availability. Tests should cover quotes, caret escaping, empty/improper args, and fallback cases.
