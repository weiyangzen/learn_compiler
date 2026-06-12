# Research: sources/rust/library/core/src/iter/traits/mod.rs

## Purpose

`traits/mod.rs` is the module hub for core iterator traits. It declares the local trait submodules and re-exports the public and internal iterator trait surface used by `core::iter`.

## Important APIs and Data Structures

- Submodules: `accum`, `collect`, `double_ended`, `exact_size`, `iterator`, and `marker`.
- Stable re-exports include `Product`, `Sum`, `Extend`, `FromIterator`, `IntoIterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `Iterator`, `FusedIterator`, and `TrustedLen`.
- Unstable re-exports include `InPlaceIterable`, `TrustedFused`, and `TrustedStep`.

## Control Flow

There is no runtime control flow in this file. Its behavior is compile-time module wiring: it loads trait definitions from sibling files and establishes the names that downstream modules and users import from the iterator traits namespace.

## Dependencies

This file depends entirely on sibling modules under `iter/traits`. Its public API is governed by stability attributes and module visibility. Because it re-exports `TrustedLen` with the stable iterator group, downstream visibility depends on the stability attributes attached to the original items.

## Integration Points

The module connects `core::iter` to all core iterator traits. It is the aggregation point that allows other iterator modules, the prelude, and user code to refer to the standard iterator traits without knowing their source files. It also exposes internal unstable markers used by adapters and collection optimizations.

## Risks

Changing exports here can be an API break even if the underlying trait files are untouched. Removing or renaming a re-export can affect public imports, rustdoc layout, compiler diagnostics, and internal adapter bounds. Stability attributes must remain aligned with the underlying trait definitions.

## Test and Build Signals

Signals include successful `core` build, rustdoc showing the expected iterator trait exports, downstream modules resolving imports from `core::iter`, and compile tests for stable versus unstable access to marker traits.
