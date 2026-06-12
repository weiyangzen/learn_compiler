# Research: sources/rust/compiler/rustc_mir_transform/src/liveness.rs

## Purpose
`liveness.rs` implements the MIR-based liveness analysis behind unused-variable, unused-assignment, and unused-capture diagnostics. It returns dead closure/coroutine capture fields to callers and emits user-facing lints for local bindings and assignments.

## Important APIs/Data Structures
- `check_liveness(tcx, def_id) -> DenseBitSet<FieldIdx>` is the query entry point.
- `PlaceSet` records user-visible locals, closure/coroutine captures, debug names, and capture projections.
- `MaybeLivePlaces` is a backward dataflow `Analysis` over tracked `PlaceIndex` values.
- `TransferFunction` maps MIR visitor place contexts to `DefUse::{Def, Use}`.
- `AssignmentResult` collects source-level assignments, ever-live places, ever-dropped places, guard merges, and diagnostic emission.
- `AccessKind::{Param, Assign, Capture}` and `Access` classify dead writes and parameters/captures.

## Control Flow
`check_liveness` skips synthetic MIR, intrinsics, naked functions, derive-generated impls, and tainted bodies. It builds a `PlaceSet` from user locals and, for closure-like bodies, captures. `FnMut` closure bodies are cloned so returns and unwind resumes loop back to `START_BLOCK`, modeling repeated calls. Debug info then supplies display names and anonymous/ignored locals are discarded.

The backward dataflow marks uses live and direct stores dead. It special-cases self-assignments, ignores drops and assertions as liveness uses, recursively queries nested closures/coroutines so dead captures are not counted as live, and marks by-reference captures live at returns/yields. `AssignmentResult` walks MIR with a results cursor, records assignments and live status at source locations, merges match-guard locals, computes dead captures, reports fully unused locals, then reports remaining unused assignments.

## Dependencies
- MIR visitor, body traversal, place context, statement, rvalue, terminator, and local metadata APIs.
- `rustc_mir_dataflow::{Analysis, Backward, ResultsCursor}` for liveness fixpoint computation.
- HIR access for parameter patterns, typo suggestions, body owners, constants, and closure metadata.
- Diagnostic structures from `crate::errors`.
- `rustc_span` symbol matching and edit-distance helpers for suggestions.

## Integration Points
- Registered in `lib.rs` as the `check_liveness` query provider.
- Forced by `mir_drops_elaborated_and_const_checked` before promoted MIR is stolen.
- Called recursively from `TransferFunction::visit_rvalue` for nested closure and coroutine aggregate operands.
- Dead capture results inform enclosing functions whether a captured operand should be considered live.
- Emits `UNUSED_VARIABLES` and `UNUSED_ASSIGNMENTS` through source-scope lint roots.

## Risks
- The analysis relies on source info and debug info; macro contexts, shorthand bindings, and generated locals require careful filtering.
- Self-assignment detection is pattern-based and must track MIR builder shapes for checked binary operations.
- Drops are mostly ignored for liveness but drop guards are filtered later using `needs_drop`, so false positives are possible if this classification changes.
- Recursive liveness queries for nested closures can affect query dependencies.
- `FnMut` body cloning to add backedges is a semantic approximation for repeated calls.

## Test/Build Signals
- UI tests should cover unused locals, assigned-only locals, overwritten assignments, unused parameters, unused captures, match guards, closures, coroutines, macro spans, and typo suggestions.
- `check_liveness` should return dead capture fields for closure-like bodies without emitting duplicate outer diagnostics.
- Debug assertions and dataflow dumps under analysis name `"liveness-lint"` help inspect transfer behavior.
- Tainted bodies and excluded definition kinds should produce an empty dead-capture set and no diagnostics.
