# Research: sources/rust/compiler/rustc_monomorphize/src/mono_checks/mod.rs

## Purpose
This module defines per-monomorphization checks and registers their query providers. It centralizes checks that should run for each collected function instance in an incremental-friendly way.

## Important APIs and Data Structures
The module declares `abi_check` and `move_check`. `check_mono_item` is the query implementation. `provide` installs `check_mono_item` and `skip_move_check_fns` into `Providers`.

## Control Flow
For a given `Instance`, `check_mono_item` fetches `tcx.instance_mir(instance.def)`, runs ABI checks, and then runs move-size checks. `provide` updates the providers table with this query and the helper query used by move checking.

## Dependencies
The module depends on `rustc_middle::query::Providers`, `Instance`, and `TyCtxt`. It delegates all substantive logic to `abi_check.rs` and `move_check.rs`.

## Integration Points
`collector.rs` calls `tcx.ensure_ok().check_mono_item(instance)` while collecting items of an instance. This makes mono checks part of mono item discovery before codegen proceeds.

## Risks
The query must remain cheap enough for every monomorphized function. Adding checks here affects incremental compilation and collection-time diagnostics. Provider registration must preserve existing providers through struct update syntax.

## Test and Build Signals
Signals come through tests for ABI diagnostics and large assignment lints. Query integration failures surface as missing checks during compiler tests or provider compilation errors.
