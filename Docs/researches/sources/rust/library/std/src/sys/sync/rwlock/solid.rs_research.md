# Research: sources/rust/library/std/src/sys/sync/rwlock/solid.rs

## Purpose
`rwlock/solid.rs` implements a SOLID/ITRON read-write lock backend using native ITRON read-write lock objects. It lazily creates and later deletes the OS object.

## Important APIs/Data Structures
- `RwLock { rwl: SpinIdOnceCell }`.
- `new_rwl()` creates an ITRON rwlock via `abi::acre_rwl`.
- Methods call `rd_rwl`, `prd_rwl`, `wr_rwl`, `pwr_rwl`, `unl_rwl`, and `unl_rwl_dow`.
- `Drop` deletes the rwlock with `del_rwl` if initialized.

## Control Flow
Read/write methods lazily initialize the native lock and call the corresponding blocking or polling ITRON operation. Unlock and downgrade call native release APIs. Drop tears down the native object.

## Dependencies
- `crate::sys::pal::abi` and ITRON error helpers.
- `SpinIdOnceCell` for lazy native ID creation.

## Integration Points
- Selected by `rwlock/mod.rs` for `target_os = "solid_asp3"`.
- Provides the internal primitive behind public rwlocks on SOLID.

## Risks
- Native rwlock deletion while locked or waited on depends on higher-level lifecycle guarantees.
- Error handling aborts on unexpected OS failures because lock state cannot be recovered safely.
- Downgrade support relies on `unl_rwl_dow` availability and semantics.

## Test/Build Signals
- SOLID builds should cover read/write/try/downgrade paths.
- OS error mapping should be validated for polling lock attempts.
