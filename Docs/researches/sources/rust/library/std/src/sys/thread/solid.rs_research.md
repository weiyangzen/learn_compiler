# Research: sources/rust/library/std/src/sys/thread/solid.rs

## Purpose
`thread/solid.rs` implements Rust thread spawning and joining for SOLID/ITRON. It manages native task creation, task lifecycle state, joining, detaching, and cleanup of task resources.

## Important APIs/Data Structures
- `Thread { inner: NonNull<ThreadInner> }`.
- `ThreadInner` holds task ID, lifecycle atomic, stack/init storage, and join coordination state.
- Lifecycle constants represent init, finished, detached, join-finalize, and terminal combinations.
- `DEFAULT_MIN_STACK_SIZE` is based on `0x4000 * size_of::<usize>()`.
- Methods `Thread::new`, `join`, `Drop`, plus helpers for task termination/deletion.
- Free functions `yield_now` and `sleep`.

## Control Flow
Thread creation allocates `ThreadInner`, creates an ITRON task with stack and entry function, starts it, and returns a handle. The task entry initializes Rust thread state, runs the closure, marks lifecycle completion, and coordinates with a joiner or self-deletion. `join` transitions lifecycle state to collect completion, while `Drop` detaches if the handle is abandoned. Sleep and yield map to ITRON timing/scheduler APIs.

## Dependencies
- ITRON ABI/task APIs and error helpers.
- `dur2reltims` for sleep conversion.
- `ThreadInit`, atomics, `UnsafeCell`, and `NonNull`.

## Integration Points
- Selected by `thread/mod.rs` for `target_os = "solid_asp3"`.
- Works with SOLID sync backends and ID-based parking.

## Risks
- Lifecycle constants intentionally alias sentinel values; state transitions must remain exact.
- Task deletion while current or external task is finishing is unsafe and platform-specific.
- Ownership of `ThreadInit` and stack memory must survive until the native task consumes them.

## Test/Build Signals
- SOLID tests should cover spawn/join, dropped join handles, sleep/yield, and task cleanup.
- Stress tests should spawn many short-lived tasks to expose lifecycle races.
