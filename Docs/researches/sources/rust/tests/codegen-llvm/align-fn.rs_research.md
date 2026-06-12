# Research: sources/rust/tests/codegen-llvm/align-fn.rs

## Purpose

`sources/rust/tests/codegen-llvm/align-fn.rs` is a LLVM IR codegen compiletest fixture. FIXME(#82232, #143834): temporarily renamed to mitigate `#[align]` nameres ambiguity The prototype's align is ignored because the align here is higher. The prototype's align is used because it is higher. The prototype's align inherited. The prototype's highest align inherited. FIXME also check `gen` et al It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `fn_align`, `method_align`, `associated_fn`, `trait_fn`, `trait_method`, `trait_method_inherit_low`, `trait_method_inherit_high`, `trait_method_inherit_default`, `inherit_highest`, `inherit_from_default_method`, `align_specified_twice_1`, `align_specified_twice_2`, `align_specified_twice_3`, `align_unmangled`, `async_align`. Types/data structures: `struct A`, `struct InstantiateDefaultMethods`, `trait T`, `trait HasDefaultImpl`. Constants/statics: `_`. Crate attributes/features: `crate_type = "lib"`, `feature(rustc_attrs)`, `feature(fn_align)`. The file carries 28 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-LABEL`, `CHECK-SAME`; notable checked labels/symbols `align`, `trait_fn`, `trait_method`, `trait_method_inherit_low`, `trait_method_inherit_high`, `trait_method_inherit_default`, `inherit_highest`, `inherit_from_default_method`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `fn_align`, `method_align`, `associated_fn`, `trait_fn`, `trait_method`, `trait_method_inherit_low`, `trait_method_inherit_high`, `trait_method_inherit_default`, `inherit_highest`, `inherit_from_default_method`, `align_specified_twice_1`, `align_specified_twice_2`, `align_specified_twice_3`, `align_unmangled`, and 1 more; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `fn_align`, `method_align`, `associated_fn`, `trait_fn`, `trait_method`, `trait_method_inherit_low` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C no-prepopulate-passes -Z mir-opt-level=0 -Clink-dead-code`; `edition: 2024`; `ignore-wasm32 aligning functions is not currently supported on wasm (#143368)`. The file carries 28 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-LABEL`, `CHECK-SAME`; notable checked labels/symbols `align`, `trait_fn`, `trait_method`, `trait_method_inherit_low`, `trait_method_inherit_high`, `trait_method_inherit_default`, `inherit_highest`, `inherit_from_default_method`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
