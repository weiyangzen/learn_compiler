# Research: sources/rust-clippy/clippy_lints/src/manual_noop_waker.rs

## Purpose
Implements `MANUAL_NOOP_WAKER`, warning on empty manual `std::task::Wake` implementations that can use `Waker::noop()`.

## Important APIs/Data Structures
`ManualNoopWaker` stores MSRV and uses HIR impl/item data directly.

## Control Flow
`check_item` matches impl blocks with an `of_trait` reference whose trait is diagnostic item `Wake`, and gates on `WAKER_NOOP`. It iterates each impl item; if any function body is non-empty, it returns without linting. If all functions are empty, it emits a help diagnostic on the trait path.

## Dependencies
Uses Rust HIR impl items, body lookup, diagnostic item `Wake`, `is_empty_block`, and MSRV configuration.

## Integration Points
Standalone late lint over items. It integrates with the standard-library `Wake` diagnostic item and feature availability through MSRV.

## Risks
The lint only looks for entirely empty method bodies, so no-op bodies with comments, statements, or equivalent behavior are not linted. It gives help rather than an automatic rewrite because construction sites may be elsewhere.

## Test/Build Signals
Tests should cover all-empty Wake impls, partially non-empty impls, non-Wake traits, MSRV gating, and impls with default or missing trait methods.
