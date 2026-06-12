# Research: sources/rust/library/std/src/thread/spawnhook.rs

## Purpose
This file implements the unstable thread spawn hook feature. Hooks are per-thread, inherited by newly spawned threads, and split into parent-side and child-side closures.

## Important APIs/Data Structures
`SPAWN_HOOKS` is a thread-local `Cell<SpawnHooks>`. `SpawnHooks` holds an optional `Arc<SpawnHook>` linked-list head and implements iterative `Drop` to avoid recursive drops. `SpawnHook` stores the parent-side hook and next pointer. `ChildSpawnHooks` carries an inherited hook snapshot and child-side closures.

## Control Flow
`add_spawn_hook()` prepends a hook to the current thread's hook list. `run_spawn_hooks(thread)` snapshots the current hook list, runs each parent-side hook with the new `Thread`, collects child closures, and returns `ChildSpawnHooks`. The new thread calls `ChildSpawnHooks::run()` to install inherited hooks and execute the child closures.

## Dependencies
It depends on `Thread`, `Cell`, iterator successors, `Arc`, and the public `thread_local!` macro.

## Integration Points
`lifecycle::spawn_unchecked()` calls `run_spawn_hooks()` unless `Builder::no_hooks()` was set, and then executes `hooks.run()` at the start of the new thread.

## Risks
Hooks can only be added, not removed, and are inherited through shared linked-list tails. TLS destruction can make `SPAWN_HOOKS.try_with` fail, in which case hooks are skipped. Hook closures run in sensitive spawn paths and can affect initialization ordering.

## Test/Build Signals
No local tests appear in this file. Coverage should come from unstable feature tests for hook inheritance, ordering, `no_hooks`, and TLS destruction behavior.
