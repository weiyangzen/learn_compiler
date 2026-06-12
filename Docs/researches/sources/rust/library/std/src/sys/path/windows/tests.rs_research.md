# Research: sources/rust/library/std/src/sys/path/windows/tests.rs

## Purpose

This file provides unit coverage for Windows path prefix parsing, long-path verbatim conversion, broken UNC components, and exact absolute-path detection.

## Important APIs/Data Structures

Tests exercise `parse_next_component`, `maybe_verbatim`, `parse_prefix`, `Prefix`, `Path::components`, `Component`, and `is_absolute_exact`.

## Control Flow

`test_parse_next_component` checks separator handling in verbatim and non-verbatim modes. `verbatim` builds long sample paths and confirms expected prefix conversion or preservation. Prefix tests validate verbatim disk and ambiguous `//?/` behavior. Component tests cover drive-only and broken UNC cases. `test_is_absolute_exact` verifies whether `GetFullPathNameW` would preserve a path exactly.

## Dependencies

The file depends on the Windows path module, `windows_prefix`, `crate::path`, and Windows wide-string helpers. Some tests are meaningful only on Windows because they call Windows path APIs.

## Integration Points

These tests guard the behavior consumed by `std::path` and all Windows filesystem APIs. They are compiled through `#[cfg(test)]` in `windows.rs`.

## Risks

Expected behavior reflects current Windows and std normalization rules; comments note some broken UNC behavior may change. Long literal paths are brittle but directly exercise MAX_PATH edge cases.

## Test/Build Signals

Successful test execution confirms prefix parser correctness, long-path conversion, NUL rejection, component iteration for edge cases, and exact absolute-path detection for device-name and `..` cases.
