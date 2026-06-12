# Research: sources/rust/compiler/rustc_sanitizers/src/kcfi/mod.rs

## Purpose

`kcfi/mod.rs` is the public module entry for LLVM Kernel Control Flow Integrity support in `rustc_sanitizers`. It exposes KCFI type metadata identifier generation through a small facade.

## Important APIs and Data Structures

- `pub mod typeid` contains KCFI type-id generation.
- Reexports expose `TypeIdOptions`, `typeid_for_fnabi`, and `typeid_for_instance` from `crate::kcfi::typeid`.

## Control Flow

There is no executable control flow in this file. Callers import KCFI APIs through this module, while implementation lives in `src/kcfi/typeid`.

## Dependencies

The file depends only on the local `kcfi::typeid` module. Documentation links the module to Rust's KCFI tracking issue context.

## Integration Points

Compiler codegen or sanitizer instrumentation can call `rustc_sanitizers::kcfi::typeid_for_fnabi` or `typeid_for_instance` to get 32-bit KCFI identifiers. The facade parallels the `cfi` module shape, making CFI and KCFI imports consistent.

## Risks

The reexported API is intentionally narrow. Changing it would break downstream compiler call sites. Since KCFI uses numeric identifiers, callers must not confuse this facade with the CFI facade that returns string metadata identifiers.

## Test and Build Signals

Build signals are successful imports of the reexported KCFI functions. Functional validation comes from `kcfi/typeid` tests or codegen tests that check the generated 32-bit constants and their relationship to the shared CFI string encoding.
