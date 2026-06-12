# Research: sources/rust/src/tools/rust-installer/src/util.rs

## Purpose

Provides filesystem helpers and the `actor!` macro support used across rust-installer implementation modules.

## Important APIs and Data Structures

Important APIs include `path_to_str`, `copy`, recursive copy helpers, file/directory creation and removal wrappers, executable creation, and path traversal through `walkdir`. The file also contains platform-specific symlink and executable-mode handling.

## Control Flow

Utility functions wrap standard filesystem operations with better `anyhow` context, preserve symlinks when copying, recursively copy directories with callbacks, and create files/directories in the forms expected by generator, combiner, scripter, and tarballer.

## Dependencies

Depends on `std::fs`, Unix/Windows platform filesystem extensions, `walkdir`, and `anyhow`. Callers depend on these wrappers for consistent error text and cross-platform behavior.

## Integration Points

Integrated throughout `combiner.rs`, `generator.rs`, `scripter.rs`, and `tarballer.rs`. The `actor!` macro shapes the Clap-compatible actor structs used by the CLI.

## Risks

Risks include platform-specific symlink semantics, non-UTF-8 paths rejected by `path_to_str`, and recursive copy behavior affecting manifest generation and overlays.

## Test and Build Signals

Signals are indirect through every installer test. Focused checks include copying symlinks, creating executable scripts, and recursive copy with callback paths.
