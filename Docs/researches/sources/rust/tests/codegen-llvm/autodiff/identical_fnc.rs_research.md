# Research: sources/rust/tests/codegen-llvm/autodiff/identical_fnc.rs

## Purpose

`sources/rust/tests/codegen-llvm/autodiff/identical_fnc.rs` is a LLVM IR codegen compiletest fixture. Each autodiff invocation creates a new placeholder function, which we will replace on llvm-ir level. If a user tries to differentiate two identical functions within the same compilation unit, then LLVM might merge them in release mode before AD. In that case we can't rewrite one of the merged placeholder function anymore, and compilation would fail. We prevent this by disabling LLVM's merge_function pass before AD. Here we implicetely test that our solution keeps working. We also explicetly test that we keep. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `square`, `square2`, `main`. Imports/includes: `std::autodiff::autodiff_reverse`. Crate attributes/features: `feature(autodiff)`. The file carries 10 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-NEXT`, `CHECK-NOT`; notable checked labels/symbols `define`, `start`, `br`, `ret`, `call`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `square`, `square2`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::autodiff::autodiff_reverse`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `square`, `square2`, `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Zautodiff=Enable -C opt-level=3  -Clto=fat`; `no-prefer-dynamic`; `needs-enzyme`. The file carries 10 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-NEXT`, `CHECK-NOT`; notable checked labels/symbols `define`, `start`, `br`, `ret`, `call`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
