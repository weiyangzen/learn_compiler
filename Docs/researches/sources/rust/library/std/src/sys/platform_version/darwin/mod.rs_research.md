# Research: sources/rust/library/std/src/sys/platform_version/darwin/mod.rs

## Purpose

This file implements runtime Apple OS version lookup for availability checks. It packs versions into a Mach-O-compatible `u32`, caches the current version, reads from sysctl or `SystemVersion.plist`, and parses version strings.

## Important APIs/Data Structures

Important items are `OSVersion`, `pack_os_version`, `pack_i32_os_version`, `current_version`, `lookup_version`, `version_from_sysctl`, `version_from_plist`, `parse_version_from_plist`, `string_version_key`, `parse_os_version`, `root_relative`, and `Deferred`.

## Control Flow

`current_version` uses an `AtomicU32` cache with zero as sentinel. `lookup_version` tries sysctl first and falls back to PList parsing. Sysctl handles iOS support-version cases specially. PList parsing loads CoreFoundation dynamically, parses a dictionary, selects `iOSSupportVersion` or `ProductVersion`, and converts the string to packed version form.

## Dependencies

The file depends on CoreFoundation wrappers, libc `sysctlbyname`, filesystem reads, environment variables for simulator roots, `NonZero`, atomics, and byte string parsing.

## Integration Points

`public_extern.rs` calls `current_version` to implement Clang-compatible availability functions. The module is selected by `platform_version/mod.rs` on Apple vendors.

## Risks

Version lookup intentionally follows Apple's compatibility behavior, including possible macOS `10.16` reporting under older SDK assumptions. Simulator and iOS/Mac Catalyst handling is subtle. Failures panic/abort because wrong availability answers are hard to debug.

## Test/Build Signals

Tests should cover sysctl vs PList equivalence, idempotent cache behavior, parsing version formats, simulator root paths, iOS support-version selection, Mac Catalyst missing-key behavior, and real `sw_vers` comparison on macOS.
