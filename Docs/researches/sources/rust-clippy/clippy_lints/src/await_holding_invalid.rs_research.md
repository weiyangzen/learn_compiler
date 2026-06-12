# Research: sources/rust-clippy/clippy_lints/src/await_holding_invalid.rs

## Purpose

`await_holding_invalid.rs` implements lints for values held across async suspension points: standard lock guards, `RefCell` refs, and user-configured disallowed types.

## Important APIs/Data Structures

The declared lints are `AWAIT_HOLDING_LOCK`, `AWAIT_HOLDING_REFCELL_REF`, and `AWAIT_HOLDING_INVALID_TYPE`. The pass type is `AwaitHolding`, which stores a `DefIdMap` built from `conf.await_holding_invalid_types`. Helpers include `check_interior_types`, `emit_invalid_type`, `is_mutex_guard`, and `is_refcell_ref`.

## Control Flow

`check_expr` looks for async coroutine closures and asks rustc for MIR coroutine witnesses. `check_interior_types` iterates captured field types in the coroutine layout, finds ADTs present in variants after await points, and emits diagnostics with span notes for all await points that keep the value alive. It distinguishes known mutex/RwLock guards, `RefCell` refs, and configured invalid types.

## Dependencies

Dependencies include Clippy configuration, `create_disallowed_map`, diagnostic helpers, rustc HIR coroutine forms, MIR `CoroutineLayout`, `TyCtxt`, `DefIdMap`, diagnostic names, and `paths::PARKING_LOT_GUARDS`.

## Integration Points

The lint pass integrates type-name configuration from Clippy with rustc's coroutine layout analysis. It is registered as a late lint pass because it needs type information and MIR coroutine witnesses.

## Risks

Risks include compiler-layout dependency, false positives when a value is manually dropped but still present in generator state, and false negatives for guard types without diagnostic names or configured paths. The configured invalid-type map must match type namespace `DefId`s.

## Test/Build Signals

Build signals are successful access to `mir_coroutine_witnesses`. Test signals should cover std and parking_lot guards, `RefCell` refs, explicit `drop`, scoped blocks, multiple await points, and custom `await_holding_invalid_types` configuration.
