# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/tests.rs

## Purpose

`tests.rs` is the module root for expression-store tests. It wires the test submodules for body lowering/scoping and signature lowering/printing.

## Important APIs and Data Structures

- `mod body;` enables the body-focused test module.
- `mod signatures;` enables the signature-focused test module.
- This file defines no runtime APIs or data structures of its own.

## Control Flow

There is no executable control flow here beyond Rust test module discovery. When the crate test target is built, the compiler descends into `body.rs`, its nested `body/block.rs` module, and `signatures.rs`.

## Dependencies

The file depends only on the sibling module files existing and compiling. All concrete dependencies are in the referenced test modules.

## Integration Points

This module is the integration point that makes expression-store tests part of the hir-def test build. Removing or renaming either module would silently drop that test area from the local module tree.

## Risks

The main risk is coverage loss: because the file is only two module declarations, changes here can disable large groups of tests without touching implementation code. It should not carry checklist or progress markers.

## Test/Build Signals

The signal is successful compilation and execution of the `expr_store::tests::body` and `expr_store::tests::signatures` subtrees during the hir-def test suite.
