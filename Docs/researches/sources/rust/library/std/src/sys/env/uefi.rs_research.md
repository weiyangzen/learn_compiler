# Research: sources/rust/library/std/src/sys/env/uefi.rs

## Purpose
Implements UEFI shell environment variable enumeration, lookup, setting, and removal.

## Important APIs/Data Structures
Top-level `env`, `getenv`, unsafe `setenv`, and unsafe `unsetenv` delegate to `uefi_env`. The inner module defines `get`, `set`, `unset`, `get_all`, `get_raw`, and `set_raw` over the UEFI Shell protocol.

## Control Flow
Lookup converts the key to raw UTF-16, opens the shell protocol, and calls `get_env`. `get_all` calls `get_env(NULL)` to receive null-separated keys, then queries each value. Setting/removal call shell `set_env` with volatile variables; removing ignores `NotFound` errors.

## Dependencies
Depends on UEFI helpers, `r_efi` shell protocol, UEFI `OsStringExt`, `NonNull`, and common `Env`.

## Integration Points
Selected by `env/mod.rs` for UEFI. It requires the UEFI Shell protocol and shares helper conversion code with other UEFI sys modules.

## Risks
Environment support can be unavailable; `env()` expects support and panics on failure. Raw pointers from shell protocol must be valid and null-terminated. edk2 may return undocumented errors.

## Test/Build Signals
Build signal is UEFI cfg. Runtime tests require shell protocol support and should cover get-all, set, unset missing key, and invalid key/value conversion.
