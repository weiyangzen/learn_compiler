# Research: sources/rust/tests/codegen-llvm/cffi/c-variadic-naked.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for C variadic ABI lowering, FFI attributes and ABI lowering. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: tests that `va_start` is not injected into naked functions

## Important APIs/data structures
- Compiletest directives: `needs-asm-support`, `needs-asm-mnemonic: ret`.
- Crate attributes: `crate_type = "lib"`, `feature(c_variadic)`, `no_std`.
- Declared Rust items: function `c_variadic`.
- Notable operations exercised: `asm!`, `naked_asm!`.

## Control flow
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.

## Dependencies
- Uses `#![no_std]` and therefore depends mainly on `core` plus compiler-provided items.
- References `core` APIs directly.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 2 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: needs-asm-support; needs-asm-mnemonic: ret.
- No direct `CHECK` assertions were found in this file; it likely serves as an auxiliary crate or smoke input for another compiletest case.
- Source size: 15 line(s); report generated for work item `group_007209` using only the listed source file.
