# Research: sources/rust-clippy/tests/ui/used_underscore_items.rs

## Purpose
Checks that references to user-defined items named with a leading underscore are linted, while external crate items, foreign functions, and macro-defined items are tolerated.

## Important APIs/Data Structures
Primary lint: `clippy::used_underscore_items`. Defines `_FooStruct`, `_foo1`, `_foo2`, nested `_foo3`, `_FooStruct2`, `_method_call`, macro `macro_wrap_func!`, and imports `external_item`.

## Control Flow
`main` constructs and calls underscore-named local items to trigger diagnostics. `external_item_call` and the `unsafe extern "C"` `_exit` declaration provide non-linting exceptions.

## Dependencies
Uses auxiliary `external_item.rs`, Rust extern blocks, and the UI expected-output format.

## Integration Points
Covers name resolution for local modules, inherent methods, nested modules, external crates, and FFI symbols.

## Risks
The lint must distinguish names users can change from dependency or ABI names they cannot change.

## Test/Build Signals
`cargo uitest` expects `used_underscore_items` diagnostics only on local item uses marked by `//~`.
