# Research: sources/rust/tests/ui/mir-dataflow/liveness-ptr.rs

## Purpose
- This test targets MIR dataflow diagnostics for initialization, uninitialization, liveness, and projected places.
- Source comments emphasize: `x` is live here since it is used in the next statement... ... but not here, even while it can be accessed through `p`.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `foo`, `main`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- Unsafe blocks intentionally reach raw pointer, transmute, custom MIR, or packed-field behavior that safe Rust would reject or avoid.
- The central control path is MIR dataflow over assignments, moves, borrows, and projections, with inline annotations marking expected diagnostics.

## Dependencies
- Imports include `std::intrinsics::rustc_peek`.
- Unstable features enabled: `core_intrinsics, rustc_attrs`.

## Integration Points
- Integrates with borrow checking and MIR dataflow tests that validate initialization and liveness facts after MIR construction.

## Risks
- MIR dataflow diagnostics are sensitive to borrowck and move-path modeling; small lowering changes can move the reported span or eliminate a diagnostic.
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR rustc_peek: bit not set`, `ERROR stop_after_dataflow ended compilation`.
