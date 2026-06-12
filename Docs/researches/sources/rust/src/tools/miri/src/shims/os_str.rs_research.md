# Research: sources/rust/src/tools/miri/src/shims/os_str.rs

## Purpose
This file provides OS string and path conversion helpers for Miri shims. It bridges target C strings or Windows wide strings with host `OsStr`/`Path` values and performs host-target path separator conversion.

## Important APIs/Data Structures
`PathConversion` distinguishes host-to-target and target-to-host conversions. `bytes_to_os_str` handles Unix byte strings directly and requires UTF-8 on non-Unix hosts. The `EvalContextExt` trait includes readers, writers, allocators, truncating wide-string writes, path readers/writers, and `convert_path`.

## Control Flow
Read helpers load null-terminated byte or u16 strings from interpreted memory. Write helpers encode `OsStr` into byte or wide strings and return success plus required length. Allocation helpers create target arrays and write terminators. `convert_path` rewrites separators and absolute-path encodings when host and target differ between Unix-like and Windows conventions.

## Dependencies
The module depends on standard OS string extensions, rustc type construction for array allocations, target OS metadata, and lower-level Miri string read/write helpers.

## Integration Points
Filesystem, environment, time-zone, and Miri extern path-conversion shims use these helpers before touching host APIs. The functions ensure paths passed to host APIs are in host form and paths returned to the interpreted program are in target form.

## Risks
Non-Unix hosts cannot faithfully represent arbitrary byte strings without UTF-8. Wide-string conversions on non-Windows hosts also pass through UTF-8/UTF-16 and may reject otherwise valid platform-specific values. Path conversion is heuristic and focuses on separator and absolute-path preservation, not full Windows path semantics.

## Test/Build Signals
Tests should cover Unix-to-Unix no-op behavior, Unix host with Windows target conversion, Windows host with Unix target conversion, buffer-too-small reporting, truncating wide writes, invalid UTF-8/UTF-16 rejection, and allocation sizes including terminators.
