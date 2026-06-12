# Research: sources/rustfmt/tests/source/cfg_mod/mod.rs

## Purpose

This module-resolution fixture exercises `cfg_attr(path = ...)` handling for rustfmt, including target-specific alternate module files.

## Important APIs and Data Structures

Visible Rust surfaces include modules: `sub_mod`, `wasm32`, `other`; attributes: `cfg_attr(feature = "foo", path = "foo.rs")`, `cfg_attr(not(feture = "foo"), path = "bar.rs")`, `cfg_attr(target_arch = "wasm32", path = "dir/dir1/dir2/wasm32.rs")`, `cfg_attr(not(target_arch = "wasm32"), path = "dir/dir1/dir3/wasm32.rs")`, `some_attr(path = "somewhere.rs")`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. Parent `mod` declarations and path attributes decide whether this child source participates in recursive formatting.

## Dependencies

The fixture depends on Rust module syntax, conditional compilation attributes. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for modules, method chains, attributes, cfg gates.

## Risks

Key risks are changing cfg-gated item association.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
