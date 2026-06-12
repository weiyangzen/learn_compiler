# Research: sources/rust/tests/codegen-llvm/avr/avr-func-addrspace.rs

## Purpose

`sources/rust/tests/codegen-llvm/avr/avr-func-addrspace.rs` is a LLVM IR codegen compiletest fixture. This test validates that function pointers can be stored in global variables and called upon. It ensures that Rust emits function pointers in the correct address space to LLVM so that an assertion error relating to casting is not triggered. It also validates that functions can be called through function pointers through traits. A call through the Fn trait must use address space 1. A call through a global variable must use address space 1. Validate that we can codegen transmutes between data ptrs and fn ptrs. It. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `transmute`, `arbitrary_black_box`, `call_through_fn_trait`, `update_bar_value`, `test`, `transmute_data_ptr_to_fn`, `transmute_fn_ptr_to_data`, `should_not_combine_addrspace`, `call_with_fn_ptr`. Types/data structures: `enum Either`. Constants/statics: `STORAGE_FOO`, `STORAGE_BAR`, `usize`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core, lang_items, intrinsics, unboxed_closures, arbitrary_self_types)`, `crate_type = "lib"`, `no_core`. The file carries 10 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-LABEL`, `CHECK-NOT`; notable checked labels/symbols `test`, `call`, `load`, `define`, `call_with_fn_ptr`, `ptrtoint`, `inttoptr`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `transmute`, `arbitrary_black_box`, `call_through_fn_trait`, `update_bar_value`, `test`, `transmute_data_ptr_to_fn`, `transmute_fn_ptr_to_data`, `should_not_combine_addrspace`, `call_with_fn_ptr`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `avr`; targets `avr-none`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `transmute`, `arbitrary_black_box`, `call_through_fn_trait`, `update_bar_value`, `test`, `transmute_data_ptr_to_fn` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `compile-flags: -Copt-level=3 --target=avr-none -C target-cpu=atmega328p --crate-type=rlib -C panic=abort`; `needs-llvm-components: avr`. The file carries 10 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-LABEL`, `CHECK-NOT`; notable checked labels/symbols `test`, `call`, `load`, `define`, `call_with_fn_ptr`, `ptrtoint`, `inttoptr`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
