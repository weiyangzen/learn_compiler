# Research: sources/rust/src/tools/miri/src/shims/unix/macos/mod.rs

## Purpose

This module file exposes the macOS-specific Unix shim submodules used by Miri: foreign item dispatch and synchronization.

## Important APIs and Data Structures

- `pub mod foreign_items;` publishes the macOS foreign item router.
- `pub mod sync;` publishes macOS-only synchronization primitives such as `os_unfair_lock` and `os_sync_wait_on_address`.

## Control Flow

There is no runtime control flow in this file. Its role is compile-time module wiring so the parent Unix shim tree can refer to `macos::foreign_items` and `macos::sync`.

## Dependencies

The module depends only on the presence of sibling files `foreign_items.rs` and `sync.rs`. Those files carry the actual dependencies on Miri, libc constants, and concurrency infrastructure.

## Integration Points

The parent Unix shim module includes this module with `mod macos;`. Target-specific foreign item routing and dynamic symbol checks use the exported `foreign_items` module, while macOS foreign items delegate synchronization calls into `sync`.

## Risks

The risk is structural: renaming, privacy changes, or removing one of these module declarations would break macOS-specific shim resolution. Because this file has no behavior, regressions usually appear as compile errors rather than subtle runtime failures.

## Test and Build Signals

The main signal is successful compilation of Miri with macOS target support. Runtime coverage belongs to the child modules: macOS foreign item emulation, dynamic symbol lookup, unfair locks, futex-style address waits, and macOS pthread condition variants.
