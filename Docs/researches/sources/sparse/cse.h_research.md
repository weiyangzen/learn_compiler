# Research: sources/sparse/cse.h

## Purpose

`cse.h` declares the public interface for Sparse's common subexpression elimination pass.

## Important APIs/Data Structures

- Forward declarations: `struct instruction` and `struct entrypoint`.
- `cse_collect(struct instruction *insn)` registers an instruction as a CSE candidate.
- `cse_eliminate(struct entrypoint *ep)` performs elimination for one linearized function entrypoint.

## Control Flow

The expected order is collect candidate instructions first, then call `cse_eliminate()` once the entrypoint and control-flow data are ready.

## Dependencies

The header is standalone except for opaque instruction and entrypoint types. Implementations and callers need linearization and flowgraph definitions.

## Integration Points

Optimization code can include this header without pulling in full instruction definitions. `cse.c` provides the implementation and relies on broader Sparse internals.

## Risks

The two-function API does not make global candidate state explicit. Callers must respect the implicit collection/elimination lifecycle or stale candidates can affect later entrypoints.

## Test/Build Signals

Header build checks should verify users can include it with opaque structs. Pass-level tests should include both API calls and confirm the global candidate table is cleared after elimination.
