# Research: sources/rust/tests/codegen-llvm/bool-cmp.rs

## Purpose

`sources/rust/tests/codegen-llvm/bool-cmp.rs` is a LLVM IR codegen compiletest fixture. This is a test for optimal Ord trait implementation for bool. See <https://github.com/rust-lang/rust/issues/66780> for more info. LLVM 10 produces (zext a) + (sext b), but the final lowering is (zext a) - (zext b). It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `cmp_bool`. Imports/includes: `std::cmp::Ordering`. Crate attributes/features: `crate_type = "lib"`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `cmp_bool`, `zext`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `cmp_bool`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::cmp::Ordering`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `cmp_bool` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C opt-level=3`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `cmp_bool`, `zext`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
