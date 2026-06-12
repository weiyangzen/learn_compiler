# Research: sources/rust/library/alloctests/testing/macros.rs

## Purpose
Defines a reusable macro for tests that need local structs with observable drop counts. It reduces boilerplate in panic and ownership tests that validate whether values are dropped exactly once.

## Important APIs/Data Structures
`struct_with_counted_drop!` has forms for a thread-local `Cell<u32>` counter and for a keyed thread-local `RefCell<HashMap<key, u32>>` counter. The generated struct derives `Clone`, `Debug`, and `PartialEq`, and implements `Drop` with an optional custom drop statement.

## Control Flow
A test invokes the macro with a struct name and counter name. The macro emits the counter, struct definition, and `Drop` implementation. When instances are dropped, the counter increments and then optional caller-provided logic runs.

## Dependencies
Uses `core::cell::Cell`, `core::cell::RefCell`, `std::collections::HashMap`, and `std::ops::Drop` through fully qualified paths. It re-exports the macro as `pub(crate)`.

## Integration Points
Imported by `testing::macros` consumers in the `alloctests` tree. It supports tests of collection cleanup, boxed slices, reference counting, and panic paths where drop counts are the observable contract.

## Risks
Thread-local counters must be reset by tests if reused. Optional drop statements can panic or mutate state, so generated types need careful use. Macro hygiene depends on the supplied identifiers and key expression.

## Test/Build Signals
Downstream tests assert counter values. Build failures would indicate macro syntax incompatibility or missing fully qualified APIs.
