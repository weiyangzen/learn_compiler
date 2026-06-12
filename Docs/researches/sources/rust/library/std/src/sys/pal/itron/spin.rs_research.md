# Research: sources/rust/library/std/src/sys/pal/itron/spin.rs

## Purpose
Provides low-level spin synchronization and one-time kernel-object ID initialization for ITRON targets.

## Important APIs/Data Structures
`SpinMutex<T>` combines an atomic boolean and `UnsafeCell<T>`. `SpinIdOnceCell<T>` stores an initialized kernel object ID plus extra data, guarded by a `SpinMutex`. `ID_UNINIT` marks the uninitialized state.

## Control Flow
`SpinMutex::with_locked` disables dispatch with `dis_dsp`, spins on `locked`, runs the closure, then releases and re-enables dispatch in a guard drop. If dispatch is already disabled, it skips locking. `SpinIdOnceCell::get_or_try_init` fast-paths existing state, otherwise initializes once under the spin mutex and publishes with release ordering.

## Dependencies
Depends on ITRON ABI calls `sns_dsp`, `dis_dsp`, `ena_dsp`, atomic types, `UnsafeCell`, and `MaybeUninit`.

## Integration Points
Used by ITRON PAL components that lazily create and share kernel object IDs while avoiding blocking during initialization.

## Risks
The initializer closure must not block or panic while dispatch is disabled. The lock is skipped when dispatch is already disabled, so callers must respect the intended single-core/inter-core synchronization model. Kernel IDs are assumed positive and fitting in `usize`.

## Test/Build Signals
Build validates atomic generic usage. Runtime signals include concurrent initialization, failed initializer retry, drop of initialized extra data, and behavior when called with dispatch already disabled.
