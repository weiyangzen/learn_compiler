# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/locals.rs

## Purpose

`locals.rs` owns the storage wrapper for MIR locals inside `FunctionCx`. Its main role is to prevent arbitrary mutation of `LocalRef` values so updates can normalize operand layouts when MIR subtyping or monomorphization changes the local type.

## Important APIs and data structures

- `Locals<'tcx, V>` wraps `IndexVec<mir::Local, LocalRef<'tcx, V>>`.
- `Index<mir::Local>` allows read-only access to local references.
- A negative `IndexMut` impl prevents direct mutable indexing.
- `Locals::empty` creates an initially empty collection.
- `Locals::indices` exposes local indices for debug-introduction passes.
- `FunctionCx::initialize_locals` installs the full local vector and warns about unexpected operand type mismatches.
- `FunctionCx::overwrite_local` is the only intended update path and adjusts operand layouts to the local's monomorphized type when needed.

## Control flow

`codegen_mir` builds a vector of `LocalRef` values, then calls `initialize_locals`. Initialization asserts the collection was empty and checks every operand local against the corresponding monomorphized MIR local type, warning if it differs.

When codegen later assigns a value to an operand local, callers use `overwrite_local`. If the new value is an `Operand`, `overwrite_local` compares its layout type with the local declaration's monomorphized type. On mismatch, it logs the subtype adjustment and rewrites `op.layout.ty` before replacing the stored local.

## Dependencies

The file depends on `IndexVec`, MIR locals, `FunctionCx`, `LocalRef`, `BuilderMethods`, and `with_no_trimmed_paths` for readable debug output.

## Integration points

- `mod.rs` initializes locals through `initialize_locals`.
- `block.rs` stores call results into operand locals through `overwrite_local`.
- Other MIR lowering code reads locals through `self.locals[local]`.
- `debuginfo.rs` iterates `locals.indices()` and reads local storage representations for naming and debug declarations.

## Risks

- Direct mutation would bypass subtype/layout correction; the module prevents that through API design.
- The current mismatch handling warns or debugs rather than ICEs in places tied to known compiler issues, so changes need care around those compatibility paths.
- `initialize_locals` assumes it is called exactly once per `FunctionCx`.

## Test/build signals

Signals include compiler builds with debug logging enabled around subtype adjustments, tests involving operand locals and monomorphized local types, and codegen tests for call results stored directly into SSA operand locals.
