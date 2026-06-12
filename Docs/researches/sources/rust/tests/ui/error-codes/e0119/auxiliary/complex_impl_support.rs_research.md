# Research: sources/rust/tests/ui/error-codes/e0119/auxiliary/complex_impl_support.rs

## Purpose
`sources/rust/tests/ui/error-codes/e0119/auxiliary/complex_impl_support.rs` is a rustc UI-test source focused on specific rustc diagnostic error-code behavior and examples. The file is driven by compiletest directives and embedded source expectations; it has 22 lines and 464 bytes. The expected behavior is diagnostic-oriented even when no explicit pass directive is present in this source file.

## Important APIs/Data Structures
- Declared Rust items: `struct M`, `trait External`.
- Item-kind counts: `struct`=1, `trait`=1.

## Control Flow
- There is no ordinary `main` entry point; control flow is exercised during parsing, name resolution, type checking, const evaluation, or auxiliary-crate compilation.
- No inline `//~` diagnostics are present, so success is checked by compilation or execution rather than matched error text.

## Dependencies
- Imports: `use std::marker::PhantomData`.

## Integration Points
- Belongs to `tests/ui/error-codes`, so it integrates with rustc compiletest as a focused regression or behavior check for specific rustc diagnostic error-code behavior and examples.
- It is part of the diagnostic stability surface and may also serve as documentation for a named error code or output format.

## Risks
- Main risk is under-specifying the regression: simplifying the source can accidentally remove the exact compiler path the UI test protects.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `0`.
- Located under `auxiliary`, so it is intended to be built as support for another UI test rather than as an isolated primary test.
