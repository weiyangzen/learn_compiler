# Research: sources/rust/src/tools/clippy/clippy_lints/src/await_holding_invalid.rs

## Purpose
This file implements three await-holding lints: configured invalid types, synchronous lock guards, and `RefCell` refs held across async suspension points.

## Important APIs/Data Structures
`AwaitHolding` stores a `DefIdMap` from disallowed type IDs to configuration entries. `AwaitHolding::new` builds that map with `create_disallowed_map`. Helpers `emit_invalid_type`, `is_mutex_guard`, and `is_refcell_ref` classify and report held types.

## Control Flow
`check_expr` identifies async coroutine closures and retrieves their coroutine layout. `check_interior_types` iterates saved field types, finds ADTs that live across coroutine variants, computes the await-point spans that retain each field, and emits the appropriate lint for mutex/RwLock guards, `RefCell` refs, or configured disallowed types.

## Dependencies
It depends on `clippy_config`, disallowed-path configuration utilities, Clippy diagnostics and path helpers, rustc HIR coroutine forms, `DefIdMap`, MIR coroutine layout, `TyCtxt`, spans, and diagnostic symbols.

## Integration Points
The pass is constructed with compiler context and Clippy configuration, then runs as a late lint. It integrates with `disallowed_types` path predicates and rustc coroutine layout internals.

## Risks
Known false positives exist for explicitly dropped guards/refs because coroutine layout can still expose held fields. The logic relies on rustc coroutine witness APIs and diagnostic item names. Configured type matching only sees resolved ADTs.

## Test/Build Signals
Tests should cover std and parking_lot guards, `Ref`/`RefMut`, configured invalid types with reasons, explicit drop false-positive cases, scoped drops, and multiple await-point notes.
