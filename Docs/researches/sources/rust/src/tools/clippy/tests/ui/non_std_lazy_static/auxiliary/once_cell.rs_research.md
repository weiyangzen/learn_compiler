# Research: sources/rust/src/tools/clippy/tests/ui/non_std_lazy_static/auxiliary/once_cell.rs

## Purpose

This auxiliary crate supports the `non_std_lazy_static` UI tests by providing local stand-ins for external lazy-initialization APIs. It exports `Lazy`, `OnceBox`, `external` so the main tests can exercise path recognition without depending on crates outside the test fixture.

## Important APIs/Data Structures

Primary lint target(s): `non_std_lazy_statics`. Functions and methods exercised: `new`, `into_value`, `force`, `force_mut`, `get`, `get_mut`. Local data types and modules: structs `Lazy`, `OnceBox`; enums none; traits none; modules `sync`, `race`. Notable method or associated-call surface: no method-heavy API surface. Macros appearing in the fixture include `unimplemented`.

## Control Flow

The file is not a standalone lint scenario; it defines minimal exported items that the neighboring UI tests import through `//@aux-build`. Its control flow is intentionally shallow, with constructors, macro expansions, or placeholder methods returning unimplemented or simple values as needed by type checking.

## Dependencies

Imports and extern crates: `use std::marker::PhantomData`. Compiletest directives: none.

## Integration Points

This file is integrated indirectly: neighboring `non_std_lazy_static` UI tests reference it with `//@aux-build` so compiletest builds a fake dependency crate before running diagnostics for `non_std_lazy_statics`. It should remain minimal and crate-shaped rather than a standalone diagnostic test.

## Risks

For `non_std_lazy_statics`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 0 `//~` annotations, and unchanged stderr/fixed-output expectations. The file is a library/auxiliary-style fixture; directive coverage is absent. Annotation-like diagnostic comments counted: 0.
