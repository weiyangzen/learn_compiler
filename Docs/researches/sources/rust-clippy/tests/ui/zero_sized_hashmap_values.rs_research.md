# Research: sources/rust-clippy/tests/ui/zero_sized_hashmap_values.rs

## Purpose
HashMap counterpart for zero-sized map value detection, including additional regressions around pointer metadata and escaping bound variables.

## Important APIs/Data Structures
Primary lint: `clippy::zero_sized_map_values`. Uses `std::collections::HashMap`, declarations mirroring the BTreeMap test, generic associated type wrappers, empty enum `E`, raw pointers, dyn `FnOnce`, and recursive lifetime type `E`.

## Control Flow
Basic `HashMap<_, ()>` positions trigger; issue functions check that complicated pointer metadata and bound-variable type computations do not ICE.

## Dependencies
Depends on type-size evaluation, generic aliases, pointer metadata, and trait-associated types.

## Integration Points
Exercises lint robustness in both ordinary API positions and compiler-edge type computations.

## Risks
The lint can cause internal errors if it eagerly evaluates size for unresolved or escaping-bound types.

## Test/Build Signals
Expected diagnostics appear only for resolved zero-sized map values.
