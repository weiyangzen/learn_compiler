# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closures-unique-type-id.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closures-unique-type-id.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides positive run-pass coverage for the source pattern named by `unboxed-closures-unique-type-id.rs`. The file-level comments state the scenario as: This code used to produce the following ICE: error: internal compiler error: get_unique_type_id_of_type() - unexpected type: closure, Closure(rustc_ast::DefId{krate: 0, node: 66}, ReScope(63)) This is a regression test for issue #17021.

## Important APIs/Data Structures

Important declared items are `fn replace_map`, `fn main`. Imports and external crate hooks are `std::ptr`. The source also exercises ``FnOnce``, `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn replace_map`, `fn main`. Runtime validation uses 1 assertion expression(s). 1 explicit unsafe block(s) mark operations whose checking is part of the scenario. The expected end state is successful compilation and execution.

## Dependencies

Configuration directives: `compile-flags: -g`. Source-level dependencies include `std::ptr`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closures-unique-type-id.rs`. Compiletest reads the directives (`run-pass`, `compile-flags: -g`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `run-pass`, `compile-flags: -g`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closures-unique-type-id.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
