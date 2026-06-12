# Research: sources/rust/tests/ui/intrinsics/non-integer-atomic.rs

## Purpose

`sources/rust/tests/ui/intrinsics/non-integer-atomic.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on compiler intrinsic typing, stability, and codegen contracts. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `non-integer-atomic.rs`.

## Important APIs and Data Structures

- Import/re-export forms under test: `std::intrinsics::{self, AtomicOrdering::*}`.
- Named types and traits: `Foo`, `Bar`, `Quux`.
- Functions and entry points include `test_bool_load`, `test_bool_store`, `test_bool_xchg`, `test_bool_cxchg`, `test_Foo_load`, `test_Foo_store`, `test_Foo_xchg`, `test_Foo_cxchg`, `test_Bar_load`, `test_Bar_store`, `test_Bar_xchg`, `test_Bar_cxchg`, `test_Quux_load`, `test_Quux_store`, and 2 more.
- Constants/statics include `dyn`.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted. The compile-fail path is anchored by 16 `ERROR` markers, which the UI harness compares against expected stderr output.

## Dependencies

- It depends on standard library paths and prelude behavior.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/intrinsics/non-integer-atomic.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the compiler intrinsic typing, stability, and codegen contracts regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/intrinsics/non-integer-atomic.rs`.
- Inline diagnostic density: 16 `ERROR` markers.
