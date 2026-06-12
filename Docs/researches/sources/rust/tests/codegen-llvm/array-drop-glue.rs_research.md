# Research: sources/rust/tests/codegen-llvm/array-drop-glue.rs

## Purpose

`sources/rust/tests/codegen-llvm/array-drop-glue.rs` is a LLVM IR codegen compiletest fixture. Ensure all the different array drop_glue functions just delegate to the slice one, rather than emitting two loops in each of the three. When this test was first written, the array drop glues came out in the seemingly-arbitrary order of 42, then 7, then 13, so to avoid potential fragility from that changing we don't check any particular order. I don't remember the parameter drop order, so write out the order the test expects. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `drop_arrays`, `drop`, `do_the_drop`. Types/data structures: `struct NeedsDrop`. Crate attributes/features: `crate_type = "lib"`. The file carries 29 FileCheck-style expectation lines; prefixes `RAW`, `RAW-NEXT`, `CHECK-LABEL`, `CHECK-NOT`, `OPT`, `CHECK`, `OPT-NEXT`; notable checked labels/symbols `inlinehint`, `drop_arrays`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `drop_arrays`, `drop`, `do_the_drop`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `drop_arrays`, `drop`, `do_the_drop` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `revisions: RAW OPT`; `compile-flags: -C opt-level=z -C panic=abort`; `[RAW] compile-flags: -C no-prepopulate-passes -Z inline-mir`. The file carries 29 FileCheck-style expectation lines; prefixes `RAW`, `RAW-NEXT`, `CHECK-LABEL`, `CHECK-NOT`, `OPT`, `CHECK`, `OPT-NEXT`; notable checked labels/symbols `inlinehint`, `drop_arrays`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
