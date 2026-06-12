# Research: sources/rust/library/std/src/sys/path/sgx.rs

## Purpose

This file supplies path syntax behavior for Fortanix SGX. It uses Unix-style separators but marks absolute path construction as unsupported.

## Important APIs/Data Structures

Important items are `is_verbatim_sep`, `parse_prefix`, `HAS_PREFIXES`, `absolute`, and `is_absolute`.

## Control Flow

Separator handling is POSIX-style `/`. `parse_prefix` always returns `None`. `absolute` delegates to `unsupported`, while `is_absolute` checks for both root and prefix presence.

## Dependencies

The file depends on `OsStr`, `Path`, `PathBuf`, `Prefix`, `io`, and `crate::sys::unsupported`.

## Integration Points

`sys/path/mod.rs` selects this module for `all(target_vendor = "fortanix", target_env = "sgx")`. It supports generic path parsing while preventing unsupported absolute-path queries from pretending to work.

## Risks

The `is_absolute` behavior is stricter than plain Unix because it requires a prefix as well as a root, which may make all ordinary rooted paths non-absolute under SGX semantics. That is likely intentional for the constrained platform but should be guarded by tests.

## Test/Build Signals

Build signals are SGX target compilation. Tests should cover separator recognition, no-prefix parsing, unsupported `absolute`, and the exact `is_absolute` contract expected by SGX std APIs.
