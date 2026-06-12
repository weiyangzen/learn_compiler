# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/mod.rs

## Purpose

`mod.rs` defines the MIR-to-SSA codegen module boundary and the master `FunctionCx` context. It orchestrates function codegen from MIR retrieval through ABI setup, local allocation, debuginfo setup, reachable block traversal, and unreachable block emission.

## Important APIs and data structures

- `CachedLlbb` tracks backend basic-block cache state: not created, created, or intentionally skipped after block merging.
- `FunctionCx` stores the current instance, MIR body, backend function, codegen context, function ABI, EH state, cached blocks, cold-block flags, locals, debuginfo, and caller location.
- `LocalRef` represents a MIR local as an addressable place, unsized place, already-generated operand, or pending operand.
- `LocalRef::new_operand` creates zero-sized operands immediately and marks non-ZST operand locals pending.
- `FunctionCx::monomorphize` instantiates MIR/types with the current instance and typing environment.
- `codegen_mir` is the module's top-level entry point.
- `optimize_use_clone`, `arg_local_refs`, and `find_cold_blocks` are local helpers.

## Control flow

`codegen_mir` asserts the instance is fully resolved, retrieves the MIR and function ABI, optionally applies the ergonomic-clone optimization, creates the backend function debug context, appends the start block, and sets the personality function when cleanup/terminate unwinding may occur.

It then constructs `FunctionCx`, computes per-local debuginfo, obtains mono-reachable reverse postorder, and runs local analysis to decide which locals need memory. Return storage, arguments, variables, and temporaries are allocated as `LocalRef` values. Argument lowering handles naked functions, spread `rust-call` tuple arguments, C variadic `VaList`, direct operand arguments, indirect arguments, unsized arguments, and implicit caller-location storage.

After locals are initialized and debug-introduced, `codegen_mir` emits all reachable blocks in traversal order through `codegen_block`, tracks unreached blocks, and emits remaining blocks as explicit unreachable backend blocks.

`find_cold_blocks` walks MIR in postorder and marks blocks cold if they end in calls to cold functions, are unreachable, or all successors are already cold.

## Dependencies

This module depends on MIR body/traversal APIs, type layout and ABI APIs, codegen function attributes, cleanup analysis, local analysis, debuginfo helpers, `OperandRef`, `OperandValue`, `PlaceRef`, `base` EH predicates, and backend traits.

## Integration points

- Exports `store_cast` from `block.rs`.
- Declares sibling MIR codegen modules: `analyze`, `block`, `constant`, `coverageinfo`, `debuginfo`, `intrinsic`, `locals`, `naked_asm`, `operand`, `place`, `rvalue`, and `statement`.
- Called by the broader codegen pipeline to lower one monomorphized instance.
- Provides `FunctionCx` services consumed by all listed MIR submodules.

## Risks

- MIR must not be arbitrarily transformed after ABI parameter attributes are deduced; the file explicitly warns about this.
- Local allocation decisions depend on `analyze::non_ssa_locals`; wrong classification can produce invalid direct operands or unnecessary allocas.
- ABI argument index tracking is subtle for indirect returns, cast padding, spread arguments, C variadics, naked functions, and `#[track_caller]`.
- Cold-block detection influences branch weights and expectations downstream.

## Test/build signals

Signals include full compiler codegen tests, MIR codegen tests for argument passing and returns, debug-info tests, unwinding tests, cold-path branch-weight tests, C variadic tests, naked-function tests, and feature-gated ergonomic clone tests. A successful stage build exercises the `FunctionCx` orchestration broadly.
