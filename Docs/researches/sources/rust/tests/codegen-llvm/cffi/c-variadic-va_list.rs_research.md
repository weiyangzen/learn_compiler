# Research: sources/rust/tests/codegen-llvm/cffi/c-variadic-va_list.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for C variadic ABI lowering, FFI attributes and ABI lowering. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Ensure that we do not remove the `va_list` passed to the foreign function when removing the "spoofed" `VaList` that is used by Rust defined C-variadics.

## Important APIs/data structures
- Compiletest directives: `needs-unwind`, `compile-flags: -Copt-level=3`.
- Crate attributes: `crate_type = "lib"`, `feature(c_variadic)`, `no_std`.
- Use declarations and external crate links: `use core::ffi::VaList`.
- Declared Rust items: function `foreign_c_variadic_1`, function `use_foreign_c_variadic_1_0`, function `use_foreign_c_variadic_1_1`, function `use_foreign_c_variadic_1_2`, function `use_foreign_c_variadic_1_3`.
- Foreign ABI declarations: extern "C" `foreign_c_variadic_1`.

## Control flow
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses `#![no_std]` and therefore depends mainly on `core` plus compiler-provided items.
- References `core` APIs directly.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 6 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: needs-unwind; compile-flags: -Copt-level=3.
- Representative FileCheck signals: `call void ({{.*}}, ...) @foreign_c_variadic_1({{.*}} %ap)`; `call void ({{.*}}, ...) @foreign_c_variadic_1({{.*}} %ap, i32 noundef{{( signext)?}} 42)`; `call void ({{.*}}, ...) @foreign_c_variadic_1({{.*}} %ap, i32 noundef{{( signext)?}} 2, i32 noundef{{( signext...`; `call void ({{.*}}, ...) @foreign_c_variadic_1({{.*}} %ap, i32 noundef{{( signext)?}} 2, i32 noundef{{( signext...`.
- Source size: 35 line(s); report generated for work item `group_007209` using only the listed source file.
