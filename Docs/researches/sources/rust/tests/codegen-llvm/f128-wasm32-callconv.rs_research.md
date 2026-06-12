# Research: sources/rust/tests/codegen-llvm/f128-wasm32-callconv.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, floating-point codegen, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: ! Verify that Rust implements the expected calling convention for `f128` an f128 is passed via registers

## Important APIs/data structures
- Compiletest directives: `add-minicore`, `compile-flags: -Copt-level=3 --target wasm32-wasip1`, `needs-llvm-components: webassembly`.
- Crate attributes: `crate_type = "lib"`, `no_std`, `no_core`, `feature(no_core, lang_items, f128)`.
- Use declarations and external crate links: `extern crate minicore`.
- Declared Rust items: function `extern_call`, function `extern_ret`, function `pass`, function `ret`, function `forward`.
- Foreign ABI declarations: extern "C" `extern_call`, extern "C" `extern_ret`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses `#![no_std]` and therefore depends mainly on `core` plus compiler-provided items.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 12 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: add-minicore; compile-flags: -Copt-level=3 --target wasm32-wasip1; needs-llvm-components: webassembly.
- Representative FileCheck signals: `@pass(`; `call void @extern_call`; `@ret(`; `store fp128 %arg1`; `ret void`.
- Source size: 49 line(s); report generated for work item `group_007209` using only the listed source file.
