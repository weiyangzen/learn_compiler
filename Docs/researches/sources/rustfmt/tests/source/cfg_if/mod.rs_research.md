# Research: sources/rustfmt/tests/source/cfg_if/mod.rs

## Purpose

This file anchors the `cfg_if` rustfmt fixture and routes formatting into a runtime-detection-like module tree.

## Important APIs and Data Structures

Visible Rust surfaces include modules: `detect`; attributes: `doc(hidden)`, `unstable(feature = "stdsimd", issue = "27731")`.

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
