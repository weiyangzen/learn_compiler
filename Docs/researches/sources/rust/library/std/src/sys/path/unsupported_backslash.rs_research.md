# Research: sources/rust/library/std/src/sys/path/unsupported_backslash.rs

## Purpose

This file provides a backslash-separator path syntax stub for targets that use Windows-like separators but do not support absolute path resolution.

## Important APIs/Data Structures

Important items are separator definitions for `\`, `is_verbatim_sep`, `parse_prefix`, `HAS_PREFIXES`, `absolute`, and `is_absolute`.

## Control Flow

`parse_prefix` always returns `None`. `absolute` delegates to `unsupported`. `is_absolute` requires both a root and a prefix, matching the unsupported Windows-like shape.

## Dependencies

The file depends on `OsStr`, `Path`, `PathBuf`, `Prefix`, `io`, and `crate::sys::unsupported`.

## Integration Points

`sys/path/mod.rs` selects this module for `target_os = "solid_asp3"`. It lets shared path code compile while clearly reporting unsupported absolute-path operations.

## Risks

Because prefixes are reported as enabled but `parse_prefix` always returns `None`, generic path behavior must tolerate a target with separator support but no recognized concrete prefixes. Absolute-path classification is intentionally narrow.

## Test/Build Signals

Build signals are Solid ASP3 target compilation. Tests should cover separator matching, unsupported `absolute`, no prefix parsing, and expected `Path::is_absolute` behavior.
