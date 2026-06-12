# Research: sources/rust/tests/codegen-llvm/atomicptr.rs

## Purpose

`sources/rust/tests/codegen-llvm/atomicptr.rs` is a LLVM IR codegen compiletest fixture. LLVM does not support some atomic RMW operations on pointers, so inside codegen we lower those to integer atomics, followed by an inttoptr cast. This test ensures that we do the round-trip correctly for AtomicPtr::fetch_byte_add, and also ensures that we do not have such a round-trip for AtomicPtr::swap, because LLVM supports pointer arguments to `atomicrmw xchg`. Portability hack so that we can say [[USIZE]] instead of i64/i32/i16 for usize. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `helper`, `atomicptr_fetch_byte_add`, `atomicptr_swap`. Imports/includes: `std::ptr::without_provenance_mut`, `std::sync::atomic::AtomicPtr`, `std::sync::atomic::Ordering::Relaxed`. Crate attributes/features: `crate_type = "lib"`. The file carries 9 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-NOT`; notable checked labels/symbols `helper`, `atomicptr_fetch_byte_add`, `llvm.lifetime.start`, `inttoptr`, `atomicptr_swap`, `ptrtoint`, `atomicrmw`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `helper`, `atomicptr_fetch_byte_add`, `atomicptr_swap`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::ptr::without_provenance_mut`, `std::sync::atomic::AtomicPtr`, `std::sync::atomic::Ordering::Relaxed`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `helper`, `atomicptr_fetch_byte_add`, `atomicptr_swap` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3 -Cno-prepopulate-passes`. The file carries 9 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-NOT`; notable checked labels/symbols `helper`, `atomicptr_fetch_byte_add`, `llvm.lifetime.start`, `inttoptr`, `atomicptr_swap`, `ptrtoint`, `atomicrmw`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
