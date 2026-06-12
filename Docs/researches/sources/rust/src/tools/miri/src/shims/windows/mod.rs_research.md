# Research: sources/rust/src/tools/miri/src/shims/windows/mod.rs

## Purpose

This module file wires together the Windows-specific Miri shim implementation. It declares the Windows shim submodules and re-exports extension traits so the rest of Miri can bring all Windows-specific methods into scope from one place.

## Important APIs/data structures

- Public module: `foreign_items`, containing the Windows foreign symbol dispatcher.
- Private modules: `env`, `fs`, `handle`, `sync`, and `thread`.
- Re-exports:
  - `env::{EvalContextExt as _, WindowsEnvVars}`
  - `fs::EvalContextExt as _`
  - `handle::EvalContextExt as _`
  - `sync::EvalContextExt as _`
  - `thread::EvalContextExt as _`

## Control flow

There is no runtime control flow in this file. Its job is compile-time module composition. By re-exporting extension traits as `_`, it makes method-resolution side effects available without introducing named imports at use sites.

## Dependencies

The file depends only on sibling modules in `shims/windows`. It is the aggregation point for Windows environment, filesystem, handle, synchronization, thread, and foreign-item dispatch functionality.

## Integration points

Other code can import `crate::shims::windows::*` and receive all Windows extension methods required by `foreign_items.rs`. This matters because the dispatcher calls methods implemented across the sibling modules as if they were methods on `MiriInterpCx`.

`WindowsEnvVars` is explicitly re-exported as a named type, indicating environment state is also used outside the private `env` module boundary.

## Risks

Because extension traits are imported anonymously, missing or conflicting trait exports can show up as method-resolution failures away from this file. The file also establishes module privacy: `fs`, `handle`, `sync`, and `thread` are private modules, so external consumers are expected to go through re-exported traits rather than direct module paths, except from sibling modules using `self::shims::windows::...`.

## Test/build signals

There are no local tests. Build success is the signal: if any re-exported trait or module name changes, Windows shim method resolution in `foreign_items.rs` and related modules will fail at compile time.
