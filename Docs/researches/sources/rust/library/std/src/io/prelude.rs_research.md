# Research: sources/rust/library/std/src/io/prelude.rs

## Purpose

`prelude.rs` defines the I/O prelude: a small glob-import module for common I/O traits. Its purpose is ergonomic, allowing users to write `use std::io::prelude::*;` in I/O-heavy code.

## Important APIs/Data Structures

- Reexports `BufRead`, `Read`, `Seek`, and `Write` from the parent `io` module.
- The module itself is stable since Rust 1.0.

## Control Flow

There is no runtime control flow. The file contains documentation, stability attributes, and a single public reexport list.

## Dependencies

The file depends on the parent module defining and exporting `BufRead`, `Read`, `Seek`, and `Write` in `io/mod.rs`.

## Integration Points

Examples in `io/mod.rs`, `impls/tests.rs`, and other standard-library I/O code use the prelude to bring trait methods such as `read`, `write_all`, `seek`, and `read_line` into method-call scope.

This module does not define behavior; it improves access to behavior defined in `io/mod.rs` and implemented in files such as `impls.rs`, `pipe.rs`, and `stdio.rs`.

## Risks

The main compatibility risk is changing the reexport set. Adding or removing traits affects glob imports and method resolution in user code. Because this is a stable prelude, changes must be conservative.

## Test/Build Signals

Compilation of examples and tests that use `std::io::prelude::*` is the primary signal. `impls/tests.rs` imports this prelude and then calls `read` and `write_all`, indirectly confirming the expected traits are exported.
