# Research: sources/rust/library/core/src/primitive.rs

## Purpose

This file exposes primitive types through `core::primitive` so macro-generated code can refer to primitives without being shadowed by local items named `bool`, `usize`, `str`, and similar names. It is a namespace-stability utility.

## Important APIs and Data Structures

- Re-exports primitive type names: `bool`, `char`, `f32`, `f64`, signed integer types, unsigned integer types, `isize`, `usize`, and `str`.
- Every export is stable under `core_primitive` since Rust 1.43.
- The module documentation demonstrates why `::core::primitive::bool` is safer than bare `bool` in generated code.

## Control Flow

There is no runtime control flow. The file is only a set of public primitive re-exports.

## Dependencies

The module depends on compiler support for primitive names as importable items and on the extern prelude behavior for absolute `::core` paths in Edition 2018 and later. It has no ordinary Rust module dependencies beyond primitive definitions supplied by the language.

## Integration Points

Procedural macros, declarative macros, derive expansions, and compiler-generated code can use `::core::primitive::<type>` paths to avoid user-defined name shadowing. The documentation also links this pattern to the extern prelude.

## Risks

The risk is mostly compatibility and documentation risk. Removing or gating any re-export would break macro expansions that rely on these stable paths. Adding missing primitives such as newer unstable float types would need stability review. The examples depend on name-resolution behavior staying aligned with the Reference.

## Test and Build Signals

Signals include successful `core` build, rustdoc rendering, stability checks for the re-exports, and macro/name-resolution tests where local items shadow primitive names. Compile-fail and passing examples in the documentation provide direct signals for the intended behavior.
