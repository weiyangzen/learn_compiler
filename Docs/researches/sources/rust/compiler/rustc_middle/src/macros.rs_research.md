# Research: sources/rust/compiler/rustc_middle/src/macros.rs

## Purpose
This file defines rustc_middle-local and exported macros for internal compiler errors and boilerplate implementations of type traversal and lifting traits.

## Important APIs/Data Structures
`bug!` emits an internal compiler error through `util::bug::bug_fmt`. `span_bug!` emits an ICE associated with a source `Span` through `util::bug::span_bug_fmt`. `TrivialLiftImpls!` generates `Lift<TyCtxt<'tcx>>` implementations returning `Self`. `TrivialTypeTraversalImpls!` generates no-op `TypeFoldable` and `TypeVisitable` impls for copy-like types without arena data. `TrivialTypeTraversalAndLiftImpls!` combines traversal and lift generation.

## Control Flow
The exported macros expand at call sites. `bug!()` without arguments expands to a default message; variadic forms format the supplied arguments. The traversal macros generate methods that return unchanged values or visitor output without walking fields.

## Dependencies
The macros rely on `crate::util::bug`, `crate::ty::{Lift, TyCtxt, TypeFoldable, TypeVisitable, TypeFolder, FallibleTypeFolder, TypeVisitor, VisitorResult}`, and the crate alias `::rustc_middle` established in `lib.rs`.

## Integration Points
`bug!` and `span_bug!` are used throughout rustc_middle and downstream rustc crates for fatal compiler-internal invariants. The trivial traversal macros are used in modules where private cache fields or scalar marker types should participate in type folding/hashing infrastructure without real traversal, such as `mir/basic_blocks.rs`.

## Risks
`bug!` and `span_bug!` terminate compilation, so misuse turns recoverable diagnostics into ICEs. Trivial traversal implementations are only sound for types that do not contain foldable arena-backed type data; applying them to a type that should be visited can hide type variables from folders/visitors. Macro paths depend on the crate alias and module layout.

## Test/Build Signals
Macro expansion is validated by downstream compile usage. Tests that exercise generated traversal impls indirectly through type folding catch missing trait methods. ICE formatting and span reporting are best validated by compiler diagnostic tests that intentionally trigger delayed or immediate bugs.
