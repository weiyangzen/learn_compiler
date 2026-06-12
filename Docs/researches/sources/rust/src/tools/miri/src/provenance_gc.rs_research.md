# Research: sources/rust/src/tools/miri/src/provenance_gc.rs

## Purpose

`provenance_gc.rs` implements garbage collection for Miri provenance-related side state. It traverses the interpreter state to find reachable allocation IDs and borrow tags, then removes unreachable borrow-tracker tags, allocation-address metadata, allocation spans, symbolic alignment entries, borrow-tracker global allocation state, and core interpreter unreachable allocations.

## Important APIs/Data Structures

- `VisitWith<'a>` is a visitor callback receiving optional `AllocId` and optional `BorTag`.
- `VisitProvenance` is implemented for primitive containers and Miri interpreter/value types that may contain provenance.
- `LiveAllocs` combines collected IDs with core allocation liveness through `is_live`.
- `EvalContextExt::run_provenance_gc` performs collection and cleanup.
- Visitor implementations cover `Provenance`, pointers, scalars, immediates, places, operands, allocations, `IoError`, `MiriInterpCx`, and containers such as `Option`, tuples, `Vec`, and `RefCell`.

## Control Flow

`run_provenance_gc` creates empty sets for tags and allocation IDs, then calls `visit_provenance` on the full interpreter context. The context visitor scans allocation contents and extra metadata, then visits all other machine values. After collection, `remove_unreachable_tags` prunes borrow-tracker tags from allocations when a borrow tracker exists. `remove_unreachable_allocs` retains only live allocation-related side-table entries, prunes allocation-address and borrow-tracker state, and asks the core interpreter to remove unreachable allocations based on the collected set.

## Dependencies

The module depends on rustc allocation and interpreter value types, `FxHashSet`, `Either`, Miri `Provenance`, `BorTag`, `AllocExtra`, `MiriAllocBytes`, `IoError`, and machine methods such as `memory.alloc_map`, `is_alloc_live`, and `remove_unreachable_allocs`.

## Integration Points

`machine.rs` calls `run_provenance_gc` from the `before_terminator` hook according to `gc_interval`. `machine.rs`, `env.rs`, and other modules implement `VisitProvenance` for their state so this GC can preserve live metadata. Borrow trackers, allocation-address tracking, allocation spans, and symbolic alignment side tables are all cleaned here.

## Risks

The central risk is missing a `VisitProvenance` implementation or forgetting to update `MiriMachine::visit_provenance` when adding a field containing pointers, allocation IDs, or borrow tags. That can produce premature metadata deletion and later false errors. Conversely, over-visiting can keep stale metadata alive and increase memory usage. The context visitor intentionally does not mark all live allocation IDs from the allocation map as collected for performance; liveness is resolved later through `LiveAllocs::is_live`.

## Test/Build Signals

Debug or low `gc_interval` runs are important because frequent GC exposes missing provenance edges. Relevant tests include borrow-tracker behavior across pointer copies, exposed/wildcard provenance, interpreter leaks, allocation-address reuse, environment/FD/TLS state containing pointers, and long-running executions that would otherwise accumulate borrow tags.
