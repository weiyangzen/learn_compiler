# Research: sources/rust/compiler/rustc_mir_dataflow/src/debuginfo.rs

## Purpose
This file provides a small utility for identifying MIR locals that appear in variable debug information. The result is a dense bit set suitable for later dataflow analyses or transformations that need to preserve or reason about debug-info-referenced locals.

## Important APIs and Data Structures
`debuginfo_locals(body: &Body<'_>) -> DenseBitSet<Local>` is the public API. It returns a bit set sized to `body.local_decls.len()`.

`DebuginfoLocals(DenseBitSet<Local>)` is a visitor wrapper that records locals encountered while walking debug info.

The implementation uses `rustc_middle::mir::visit::Visitor`, `Body`, `Local`, `PlaceContext`, `Location`, and `DenseBitSet`.

## Control Flow
`debuginfo_locals` initializes an empty dense bit set, iterates over `body.var_debug_info`, and calls `visit_var_debug_info` for each record. The MIR visitor machinery descends through the debug info structure.

`DebuginfoLocals::visit_local` is invoked by the visitor whenever a `Local` appears in visited debug info. It inserts that local into the bit set.

After all debug-info records are visited, `debuginfo_locals` returns the collected set.

## Dependencies
The file depends on `rustc_index::bit_set::DenseBitSet` and MIR definitions/visitor traits from `rustc_middle::mir`.

It does not depend on other local modules in this subset.

## Integration Points
Consumers in `rustc_mir_dataflow` can call `debuginfo_locals` before running analyses or transformations that treat debug-info locals specially. Because it uses the standard MIR visitor, it stays aligned with MIR debug-info structure changes as long as `visit_var_debug_info` visits all relevant local occurrences.

## Risks
The utility only visits `body.var_debug_info`; locals used elsewhere in MIR statements, terminators, or declarations are intentionally ignored. Callers must not interpret the result as all locals used by the body.

If MIR debug info gains local references that the visitor does not traverse, this function will under-report. If `local_decls` and local indices are inconsistent, insertion could panic or assert inside the bit set.

## Test and Build Signals
Relevant tests would build MIR with variable debug info containing direct locals and projected places, then assert that referenced locals are present in the returned set.

Build signals are straightforward: changes to MIR visitor trait signatures, `VarDebugInfo` traversal, `DenseBitSet`, or `Local` indexing will break compilation or require updates.
