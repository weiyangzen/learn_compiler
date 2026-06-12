# Research: sources/rust/tests/codegen-llvm/cffi/c-variadic-opt.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for C variadic ABI lowering, FFI attributes and ABI lowering, constant emission and optimization, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Ensure that `va_start` and `va_end` are properly injected even when the "spoofed" `VaList` is not used.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C opt-level=3`.
- Crate attributes: `crate_type = "lib"`, `feature(c_variadic)`, `no_std`.
- Use declarations and external crate links: `use core::ffi::VaList`.
- Declared Rust items: function `vprintf`, function `c_variadic_no_use`.
- Foreign ABI declarations: extern "C" `vprintf`.
- Notable operations exercised: `llvm.`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.

## Dependencies
- Uses `#![no_std]` and therefore depends mainly on `core` plus compiler-provided items.
- References `core` APIs directly.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 2 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -C opt-level=3.
- Representative FileCheck signals: `call void @llvm.va_start`; `call void @llvm.va_end`.
- Source size: 19 line(s); report generated for work item `group_007209` using only the listed source file.
