# Research: sources/llvm-project/polly/include/polly/FlattenSchedule.h

## Purpose

`FlattenSchedule.h` declares the SCoP-level pass entry point for flattening schedules. It is meant to make ISL union-map schedules easier to read for debugging and tests, not to drive optimization decisions.

## Important APIs and Data Structures

- `void runFlattenSchedulePass(Scop &S)` mutates or rewrites the schedule associated with a `Scop`.
- `Scop` is forward-declared, keeping this wrapper header small.

## Control Flow

The pass receives a `Scop`, obtains its schedule in the implementation, applies the flattening algorithm from `FlattenAlgo.h`, and writes the flattened schedule back to the SCoP if appropriate. It sits after SCoP construction and before later phases that may inspect printed schedule form.

## Dependencies

There are no direct includes beyond the header guard; the interface depends only on the Polly `Scop` abstraction.

## Integration Points

`Pass/PhaseManager.h` includes a `Flatten` phase. This pass is the phase's likely action and bridges the algorithm-only `flattenSchedule` API with Polly's `Scop` model.

## Risks

Although intended for debugging, it still changes the schedule representation. Running it before transformations that assume original schedule shape could affect diagnostics or downstream expectations. Correctness depends on preserving instance order.

## Test and Build Signals

Good tests compare printed schedules and ensure the transformed SCoP remains schedulable. Build failures would indicate signature drift in `Scop` schedule APIs or missing includes in the implementation.
