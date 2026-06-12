# Research: sources/rust/tests/ui/mir-dataflow/inits-1.rs

## Purpose
- This test targets MIR dataflow diagnostics for initialization, uninitialization, liveness, and projected places.
- Source comments emphasize: General test of maybe_inits state computed by MIR dataflow. `ret` starts off uninitialized, so we get an error report here. All function formal parameters start off initialized.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `foo`, `main`.
- Structs: `S`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- The central control path is MIR dataflow over assignments, moves, borrows, and projections, with inline annotations marking expected diagnostics.

## Dependencies
- Imports include `std::intrinsics::rustc_peek`, `std::mem::{drop, replace}`.
- Unstable features enabled: `core_intrinsics, rustc_attrs`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points
- Integrates with borrow checking and MIR dataflow tests that validate initialization and liveness facts after MIR construction.

## Risks
- MIR dataflow diagnostics are sensitive to borrowck and move-path modeling; small lowering changes can move the reported span or eliminate a diagnostic.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR rustc_peek: bit not set`, `ERROR stop_after_dataflow ended compilation`.
