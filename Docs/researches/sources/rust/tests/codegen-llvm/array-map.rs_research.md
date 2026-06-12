# Research: sources/rust/tests/codegen-llvm/array-map.rs

## Purpose

`sources/rust/tests/codegen-llvm/array-map.rs` is a LLVM IR codegen compiletest fixture. This test is checking that LLVM can SRoA away a bunch of the overhead, like fully moving the iterators to registers. Notably, previous implementations of `map` ended up `alloca`ing the whole `array::IntoIterator`, meaning both a hard-to-eliminate `memcpy` and that the iteration counts needed to be written out to stack every iteration, even for infallible operations on `Copy` types. This is still imperfect, as there's more copies than would be ideal, but hopefully work like #103830 will improve that in future, and. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `short_integer_map`, `long_integer_map`. Crate attributes/features: `crate_type = "lib"`. The file carries 11 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`, `CHECK-NOT`; notable checked labels/symbols `short_integer_map`, `load`, `shl`, `or`, `store`, `long_integer_map`, `start`, `alloca`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `short_integer_map`, `long_integer_map`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `short_integer_map`, `long_integer_map` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C opt-level=3 -C target-cpu=x86-64-v3`; `only-x86_64`. The file carries 11 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`, `CHECK-NOT`; notable checked labels/symbols `short_integer_map`, `load`, `shl`, `or`, `store`, `long_integer_map`, `start`, `alloca`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
