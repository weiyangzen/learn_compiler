# Research: sources/rust/tests/codegen-llvm/cffi/c-variadic.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for C variadic ABI lowering, FFI attributes and ABI lowering, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Ensure that we correctly call foreign C-variadic functions. Ensure that `va_start` and `va_end` are properly injected.

## Important APIs/data structures
- Compiletest directives: `needs-unwind`, `compile-flags: -C no-prepopulate-passes -Copt-level=0`.
- Crate attributes: `crate_type = "lib"`, `feature(c_variadic)`, `no_std`.
- Use declarations and external crate links: `use core::ffi::VaList`.
- Declared Rust items: function `foreign_c_variadic_0`, function `use_foreign_c_variadic_0`, function `c_variadic`, function `test_c_variadic_call`.
- Foreign ABI declarations: extern "C" `foreign_c_variadic_0`.
- Notable operations exercised: `llvm.`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- Loops or repeated operations are present to make the intended lowering visible.

## Dependencies
- Uses `#![no_std]` and therefore depends mainly on `core` plus compiler-provided items.
- References `core` APIs directly.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 10 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: needs-unwind; compile-flags: -C no-prepopulate-passes -Copt-level=0.
- Representative FileCheck signals: `call void (i32, ...) @foreign_c_variadic_0([[PARAM:i32( signext)?]] 0)`; `call void (i32, ...) @foreign_c_variadic_0([[PARAM]] 0, [[PARAM]] 42)`; `call void (i32, ...) @foreign_c_variadic_0([[PARAM]] 0, [[PARAM]] 42, [[PARAM]] 1024)`; `call void (i32, ...) @foreign_c_variadic_0([[PARAM]] 0, [[PARAM]] 42, [[PARAM]] 1024, [[PARAM]] 0)`; `call void @llvm.va_start`.
- Source size: 48 line(s); report generated for work item `group_007209` using only the listed source file.
