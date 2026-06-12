# Research: sources/rustfmt/tests/source/cfg_if/lib.rs

## Purpose

This file anchors the `cfg_if` rustfmt fixture and routes formatting into a runtime-detection-like module tree.

## Important APIs and Data Structures

Visible Rust surfaces include modules: `detect`; macros: `cfg_if!`; imports: `std::{arch, fs, io, mem, sync}`, `core::{arch, mem, sync}`; attributes: `macro_use`, `cfg_attr(test, macro_use(println))`, `allow(unused_imports)`, `cfg(test)`, `macro_use(println)`, `cfg(feature = "std_detect_dlsym_getauxval")`, and 2 more.

## Control Flow

The formatter or compiler-style module loader starts here, applies crate/module attributes, and descends into declared child modules.

## Dependencies

The file depends on sibling files in the cfg_if fixture and Rust module resolution.

## Integration Points

It integrates the cfg_if subtree into rustfmt source/target comparison tests as a crate-like module root.

## Risks

Key risks are disconnecting child modules, losing crate attributes, or hiding cfg-heavy fixtures from recursive formatting.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
