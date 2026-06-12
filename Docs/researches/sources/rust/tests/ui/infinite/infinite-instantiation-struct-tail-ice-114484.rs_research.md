# Research: sources/rust/tests/ui/infinite/infinite-instantiation-struct-tail-ice-114484.rs

## Purpose

`sources/rust/tests/ui/infinite/infinite-instantiation-struct-tail-ice-114484.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on recursive type, macro, or autoderef termination. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `infinite-instantiation-struct-tail-ice-114484.rs`.

## Important APIs and Data Structures

- Import/re-export forms under test: `std::marker::PhantomData`.
- Named types and traits: `VirtualWrapper`, `Vtable`, `SomeData`, `MyTrait`.
- Impl blocks exercise receiver, trait, or coherence resolution for `VirtualWrapper<T, L>`, `MyTrait for VirtualWrapper<T, L>`, `Vtable<T> where T: MyTrait + 'static,`, `MyTrait for SomeData<N>`.
- Functions and entry points include `virtualize`, `wrap`, `virtualize_my_trait`, `gen_vtable_ptr`, `main`.
- Constants/statics include `L`, `T`, `Self`, `unsafe`, `fn`, `dyn`, `LEVELS`, `N`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted. The compile-fail path is anchored by 13 `ERROR` markers, which the UI harness compares against expected stderr output.

## Dependencies

- It depends on standard library paths and prelude behavior.
- Compile flags affect the test: `compile-flags: --diagnostic-width=100 -Zwrite-long-types-to-disk=yes`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/infinite/infinite-instantiation-struct-tail-ice-114484.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the recursive type, macro, or autoderef termination regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/infinite/infinite-instantiation-struct-tail-ice-114484.rs`.
- Relevant compile flags: `compile-flags: --diagnostic-width=100 -Zwrite-long-types-to-disk=yes`.
- Inline diagnostic density: 13 `ERROR` markers.
