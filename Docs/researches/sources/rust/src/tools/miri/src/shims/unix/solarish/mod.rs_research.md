# Research: sources/rust/src/tools/miri/src/shims/unix/solarish/mod.rs

## Purpose

This module file exposes the Solarish-specific foreign item router used by Miri for Solaris and Illumos targets.

## Important APIs and Data Structures

- `pub mod foreign_items;` publishes the Solarish foreign item dispatch module.

## Control Flow

There is no runtime control flow in this file. It is compile-time module wiring for the target-specific Unix shim tree.

## Dependencies

The file depends only on the sibling `foreign_items.rs` module. That module contains the actual dependencies on shared Unix, epoll/eventfd, socket, filesystem, thread, and system-info shims.

## Integration Points

The parent Unix module declares `mod solarish;`, and target selection code can use `solarish::foreign_items` for Solaris/Illumos foreign item emulation and dynamic symbol checks.

## Risks

The main risk is accidental module visibility breakage. Removing or renaming this declaration would prevent Solarish foreign item emulation from compiling or being reachable.

## Test and Build Signals

The primary signal is successful compilation for Solaris and Illumos targets. Runtime behavior is validated through the child foreign item router: XNet socket wrappers, Illumos epoll/eventfd, thread naming, errno access, stack bounds, `pset_info`, and sysconf.
