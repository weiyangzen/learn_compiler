# Research: sources/rust/tests/codegen-llvm/array-cmp.rs

## Purpose

`sources/rust/tests/codegen-llvm/array-cmp.rs` is a LLVM IR codegen compiletest fixture. Ensure the asm for array comparisons is properly optimized. Ensure that, after all the optimizations have run, the happy path just checks `eq` on each corresponding pair and moves onto the next one if it is. Then there's a dedup'd comparison for the place that's different. (As opposed to, say, running a full `[su]cmp` as part of checking equality.) This is written quite specifically because different library code was triggering <https://github.com/llvm/llvm-project/issues/132678> along the way, so this has enough. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `compare`, `array_of_tuple_le`. Crate attributes/features: `crate_type = "lib"`. The file carries 36 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`, `CHECK-NOT`; notable checked labels/symbols `compare`, `start`, `ret`, `array_of_tuple_le`, `cmp`, `br`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `compare`, `array_of_tuple_le`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `compare`, `array_of_tuple_le` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C opt-level=2`; `needs-deterministic-layouts (checks depend on tuple layout)`. The file carries 36 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`, `CHECK-NOT`; notable checked labels/symbols `compare`, `start`, `ret`, `array_of_tuple_le`, `cmp`, `br`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
