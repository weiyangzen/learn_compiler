# Research: sources/rust/compiler/rustc_const_eval/src/lib.rs

## Purpose

`lib.rs` is the crate root for `rustc_const_eval`. It declares crate features/modules, registers query and hook providers, and exposes the interpreter shutdown flag used after Ctrl-C.

## Important APIs/Data Structures

- Feature gates include `array_try_map`, `decl_macro`, `deref_patterns`, `never_type`, `slice_ptr_get`, `trait_alias`, `unqualified_local_imports`, and `yeet_expr`.
- Public modules are `check_consts`, `const_eval`, `interpret`, and `util`; `errors` is private.
- `provide` wires query providers and hooks into `rustc_middle::util::Providers`.
- `CTRL_C_RECEIVED` is a global `AtomicBool` read by the interpreter.

## Control Flow

During compiler setup, `provide` delegates const-eval query registration to `const_eval::provide`, then assigns individual query providers for variant tags, const values, allocations, static initializers, valtrees, validity requirements, scalar validation, caller locations, and user-output constant destructuring.

## Dependencies

The crate root depends on `rustc_middle::ty` and `Providers`, plus sibling modules that supply provider functions. It uses `std::sync::atomic::AtomicBool` for the interrupt signal.

## Integration Points

This file is integrated by rustc's provider registration path. Its hooks connect const-eval implementation code to compiler queries such as `eval_to_const_value_raw`, `eval_static_initializer`, `check_validity_requirement`, and `const_caller_location`.

## Risks

Provider signatures are brittle against query/hook API changes. Missing a registration can produce delayed query panics or fallback behavior elsewhere in rustc. `CTRL_C_RECEIVED` is global mutable state and should remain limited to interrupt polling.

## Test/Build Signals

A successful stage build is the primary signal. Query-level tests for const evaluation, valtrees, static initializers, `#[track_caller]` locations, and validity requirements exercise these registrations.
