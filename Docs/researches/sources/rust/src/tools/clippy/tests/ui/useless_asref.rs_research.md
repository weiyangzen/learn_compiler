# Research: sources/rust/src/tools/clippy/tests/ui/useless_asref.rs

## Purpose
Clippy UI regression fixture for `useless_asref` with supporting coverage for `explicit_auto_deref`, `uninlined_format_args`, `map_clone`. The file is 296 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `useless_asref`, `explicit_auto_deref`, `uninlined_format_args`, `map_clone`, `needless_pass_by_ref_mut`, `redundant_closure`, `should_implement_trait`, `double_parens`, `needless_borrow`, `clone_on_copy`.
- Crate attributes/directives include: `deny(clippy::useless_asref)`.
- Functions: `as_ref`, `foo_rstr`, `foo_rslice`, `foo_mrslice`, `foo_rrrrmr`, `not_ok`, `ok`, `foo_mrt`, `foo_rt`, `generic_not_ok`, `generic_ok`, `foo`, and 10 more.
- Types and traits: `FakeAsRef`, `MoreRef`, `Struct`, `Foo`, `InnerStruct`, `Wrap`, `NonCloneableError`, `Issue12357`, `Wrapper`, `T`, `Identity`.
- Modules/macros: `issue12135`.
- Method-call surface under test includes: `as_ref`, `as_mut`, `to_owned`, `map`, `clone`, `method`, `to_string`, `iter`, `collect`, `id`.
- Macro-call surface includes: `println`, `vec`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `as_ref`, `foo_rstr`, `foo_rslice`, `foo_mrslice`, `foo_rrrrmr`, and 16 more isolate individual cases; modules `issue12135` group issue regressions or special environments.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::fmt::Debug`
- `std::ops::Deref`
- `std::rc::{Rc, Weak as RcWeak}`
- `std::sync::{Arc, Weak as ArcWeak}`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- Broad fixture coverage means small source edits can affect many expected diagnostic spans.

## Test/build signals
- Expected diagnostics are encoded with 23 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
