# Research: sources/rust/library/std/src/sys/path/unix.rs

## Purpose

This file implements generic Unix-like path syntax support. It defines `/` as the separator, provides no prefixes, and builds absolute paths without resolving symlinks or changing POSIX-significant slash semantics.

## Important APIs/Data Structures

Important items are `is_verbatim_sep`, `parse_prefix`, `HAS_PREFIXES`, `absolute`, and `is_absolute`.

## Control Flow

`absolute` strips an initial `.` component, chooses either an empty root base for absolute paths or `env::current_dir` for relative paths, preserves exactly two leading slashes as implementation-defined POSIX syntax, extends normalized components, and preserves trailing slash by pushing an empty component. `is_absolute` varies by cfg: Unix-like targets use `has_root`, while other fallback contexts require root and prefix.

## Dependencies

The file depends on `env::current_dir`, `Path`, `PathBuf`, `OsStr`, `Prefix`, and byte-level path access.

## Integration Points

It is the default `sys/path` implementation selected by `mod.rs` for Unix-like and otherwise unhandled targets. It backs `Path::absolute` and component behavior for those platforms.

## Risks

The function intentionally does not canonicalize `..` through filesystem resolution, preserving semantics. Incorrect handling of exactly two leading slashes or trailing slash would violate POSIX pathname rules.

## Test/Build Signals

Tests should cover relative paths, rooted paths, `.` stripping, `..` preservation, exactly two leading slashes, more than two leading slashes, trailing slash preservation, and cfg-specific `is_absolute`.
