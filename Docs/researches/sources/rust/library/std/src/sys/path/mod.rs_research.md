# Research: sources/rust/library/std/src/sys/path/mod.rs

## Purpose

This file is the dispatcher for platform-specific path syntax support. It defines a macro for path separator constants and selects the implementation for Windows, SGX, Solid ASP3, UEFI, Cygwin, or Unix-like fallback.

## Important APIs/Data Structures

The key macro is `path_separator_bytes!`, which creates `SEPARATORS`, `SEPARATORS_STR`, and `is_sep_byte`. The module re-exports each selected platform implementation's `parse_prefix`, `absolute`, `is_absolute`, separator helpers, and prefix constants.

## Control Flow

At compile time, `cfg_select!` chooses exactly one implementation module and publicly re-exports its contents. There is no runtime dispatch in this file.

## Dependencies

The file depends on compile-time cfg evaluation and `str::from_utf8` in a const context inside the separator macro. It references sibling modules in `sys/path`.

## Integration Points

This module is the bridge between generic `std::path` code and platform-specific syntax rules. Component parsing, absolute-path conversion, and separator behavior are consumed by `Path`, `PathBuf`, and related APIs.

## Risks

Wrong cfg selection would apply incorrect path semantics to an entire target. The separator macro only supports ASCII bytes and panics at compile time for invalid separators.

## Test/Build Signals

Build signals are successful cfg selection for every std target. Test signals include platform-specific `Path` component tests, separator matching, prefix availability, and absolute-path behavior on each selected module.
