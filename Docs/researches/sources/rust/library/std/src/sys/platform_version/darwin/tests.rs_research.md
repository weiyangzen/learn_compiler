# Research: sources/rust/library/std/src/sys/platform_version/darwin/tests.rs

## Purpose

This file tests Darwin platform version lookup, availability comparison, PList parsing, and version string parsing.

## Important APIs/Data Structures

Tests use `__isOSVersionAtLeast`, `lookup_version`, `version_from_sysctl`, `version_from_plist`, `parse_version_from_plist`, `parse_os_version`, `pack_os_version`, `CFHandle`, and `Command`.

## Control Flow

Tests check baseline availability, saturated high versions, optional comparison with `sw_vers`, sysctl/PList consistency, lookup idempotence, many real-world PList fixtures, invalid/empty PList panics, and parsing edge cases such as leading zeroes, too many parts, missing digits, and overflow.

## Dependencies

The file depends on the Darwin version modules, CoreFoundation dynamic loading, `std::process::Command` for `sw_vers`, and target cfg attributes for macOS and Mac Catalyst behavior.

## Integration Points

It is included by `darwin/mod.rs` under `#[cfg(test)]`. The tests guard the availability symbols used by linked Apple-language code.

## Risks

Some tests require CoreFoundation and Apple platform files, and `sw_vers` is only meaningful on host macOS. Fixture expectations vary by target OS and ABI, especially iOS and Mac Catalyst.

## Test/Build Signals

Passing tests signal correct version packing, current-version lookup, PList key selection, malformed input handling, and exported availability function comparisons.
