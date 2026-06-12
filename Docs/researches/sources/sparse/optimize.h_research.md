# Research: sources/sparse/optimize.h

## Purpose
`optimize.h` is the small public interface for running Sparse's IR optimizer on an entrypoint.

## Important APIs/Data Structures
- Forward declares `struct entrypoint`.
- Declares `void optimize(struct entrypoint *ep);`.

## Control Flow
There is no runtime control flow in the header. It allows callers to invoke the optimizer without depending on the full entrypoint definition at declaration time.

## Dependencies
No includes are needed. The implementation in `optimize.c` supplies the actual dependency-heavy pipeline.

## Integration Points
- Included by code that has or creates a `struct entrypoint` and wants to run optimizer passes.
- Keeps optimizer consumers decoupled from `flowgraph`, `ssa`, `cse`, and liveness headers unless they need those APIs directly.

## Risks
- The API exposes no pass-selection parameter; behavior depends on global pass flags configured elsewhere.
- Callers must pass a fully initialized entrypoint compatible with the linearized IR pipeline.

## Test/Build Signals
- Header build signal is compile-time: consumers should compile with only a forward declaration.
- Functional validation belongs to `optimize.c` tests that call `optimize()` with pass flags set.
