# Research: sources/rust/tests/codegen-llvm/atomic-operations.rs

## Purpose

`sources/rust/tests/codegen-llvm/atomic-operations.rs` is a LLVM IR codegen compiletest fixture. Code generation of atomic operations. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `compare_exchange`, `compare_exchange_weak`. Imports/includes: `std::sync::atomic::AtomicI32`, `std::sync::atomic::Ordering::*`. Crate attributes/features: `crate_type = "lib"`. The file carries 32 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `compare_exchange`, `cmpxchg`, `compare_exchange_weak`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `compare_exchange`, `compare_exchange_weak`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::sync::atomic::AtomicI32`, `std::sync::atomic::Ordering::*`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `compare_exchange`, `compare_exchange_weak` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3`. The file carries 32 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `compare_exchange`, `cmpxchg`, `compare_exchange_weak`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
