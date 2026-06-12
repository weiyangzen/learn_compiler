# Research: sources/rust/compiler/rustc_const_eval/src/util/caller_location.rs

## Purpose

`caller_location.rs` builds the constant `core::panic::Location` values used for `#[track_caller]` and related caller-location queries.

## Important APIs/Data Structures

- `alloc_caller_location` allocates and initializes a `PanicLocation` instance in a compile-time interpreter.
- `const_caller_location_provider` is the provider hook returning a `mir::ConstValue` pointer to the interned location.
- It writes filename, line, and column fields, respecting `-Z location-detail` redaction settings.

## Control Flow

The provider creates a read-only const-eval context, calls `alloc_caller_location`, interns the resulting allocation recursively as a constant, and returns the place pointer as a scalar const value. Allocation first creates a nul-terminated filename byte allocation, constructs a slice immediate for it, resolves the `PanicLocation` lang item with erased lifetime arguments, allocates the struct, and writes the three fields.

## Dependencies

The file depends on compile-time interpreter construction, allocation/interning APIs from `interpret`, the `PanicLocation` lang item, MIR `ConstValue`, span symbols, and session `location_detail` options.

## Integration Points

It is registered from `lib.rs` as `providers.hooks.const_caller_location`, so track-caller lowering and const folding can request stable caller-location constants.

## Risks

The filename must not contain nul bytes and the code asserts that invariant. Lang-item shape changes or field-order changes in `core::panic::Location` would break the hard-coded three-field initialization. Interning is expected not to fail; failure is treated as a compiler bug.

## Test/Build Signals

Signals include track-caller UI tests, panic-location const tests, redacted-location option tests, and builds that exercise the `PanicLocation` lang item layout.
