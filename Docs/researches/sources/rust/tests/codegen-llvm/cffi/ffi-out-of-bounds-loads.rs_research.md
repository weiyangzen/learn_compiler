# Research: sources/rust/tests/codegen-llvm/cffi/ffi-out-of-bounds-loads.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Regression test for #29988

## Important APIs/data structures
- Compiletest directives: `add-minicore`, `revisions: linux apple`, `compile-flags: -Copt-level=0 -Cno-prepopulate-passes -Zlint-llvm-ir`, `[linux] compile-flags: --target x86_64-unknown-linux-gnu`, `[linux] needs-llvm-components: x86`, `[apple] compile-flags: --target x86_64-apple-darwin`, `[apple] needs-llvm-components: x86`.
- Crate attributes: `feature(no_core, lang_items)`, `crate_type = "lib"`, `no_std`, `no_core`.
- Use declarations and external crate links: `extern crate minicore`, `use minicore::*`.
- Declared Rust items: function `foo`, function `test`, struct `S`.
- Foreign ABI declarations: extern "C" `foo`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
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
- The file contains 4 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: add-minicore; revisions: linux apple; compile-flags: -Copt-level=0 -Cno-prepopulate-passes -Zlint-llvm-ir; [linux] compile-flags: --target x86_64-unknown-linux-gnu; [linux] needs-llvm-components: x86; [apple] compile-flags: --target x86_64-apple-darwin; [apple] needs-llvm-components: x86.
- Representative FileCheck signals: `@test`; `[[LOAD:%.+]] = load { i64, i32 }, ptr [[ALLOCA]], align 8`; `call void @foo({ i64, i32 } [[LOAD]])`.
- Source size: 41 line(s); report generated for work item `group_007209` using only the listed source file.
