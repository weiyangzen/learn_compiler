# Research: sources/rust/compiler/rustc_ast/src/expand/mod.rs

## Purpose

`expand/mod.rs` is the small module root for AST definitions shared by macro/syntax expansion and downstream compiler crates such as `rustc_middle`.

## Important APIs and Data Structures

- Re-exports derive traits/macros into the module namespace via `use rustc_macros::{Decodable, Encodable, StableHash};`.
- Declares public submodules `allocator`, `autodiff_attrs`, and `typetree`.

## Control Flow

The file has no runtime control flow. It organizes expansion-related AST support modules and makes derive names available for submodules that import them through `crate::expand`.

## Dependencies

It depends only on `rustc_macros` and its three child modules.

## Integration Points

Consumers import expansion support through `crate::expand::*` or child modules. `autodiff_attrs.rs` and `typetree.rs` use the derive names from this module path, which keeps their imports local to expansion support.

## Risks

Because this module is a re-export-style namespace, removing or renaming imported derive names can break child modules. Adding child modules here exposes new expansion support API from `rustc_ast`.

## Test and Build Signals

Compilation of `rustc_ast` is the primary signal. Child module tests for allocator, autodiff, and typetree behavior indirectly validate this module's exports and visibility.
