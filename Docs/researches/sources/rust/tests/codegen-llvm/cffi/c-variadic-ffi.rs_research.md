# Research: sources/rust/tests/codegen-llvm/cffi/c-variadic-ffi.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for C variadic ABI lowering, FFI attributes and ABI lowering, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: ! Test calling variadic functions with various ABIs. Crucially, this is *always* the C calling convention, even on Windows.

## Important APIs/data structures
- Compiletest directives: `add-minicore`, `compile-flags: -Z merge-functions=disabled`, `revisions: x86_32 x86_32_win x86_64 aarch64 arm32`, `[x86_64] compile-flags: --target x86_64-unknown-linux-gnu`, `[x86_64] needs-llvm-components: x86`, `[x86_32_win] compile-flags: --target i686-pc-windows-msvc`, `[x86_32_win] needs-llvm-components: x86`, `[x86_32] compile-flags: --target i686-unknown-linux-gnu``, plus 5 more directive(s).
- Crate attributes: `crate_type = "lib"`, `feature(no_core)`, `no_core`.
- Use declarations and external crate links: `extern crate minicore`.
- Declared Rust items: function `c`, function `system`, function `cdecl`, function `sysv`, function `win`, function `efiapi`, function `aapcs`.

## Control flow
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 5 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: add-minicore; compile-flags: -Z merge-functions=disabled; revisions: x86_32 x86_32_win x86_64 aarch64 arm32; [x86_64] compile-flags: --target x86_64-unknown-linux-gnu; [x86_64] needs-llvm-components: x86; [x86_32_win] compile-flags: --target i686-pc-windows-msvc; [x86_32_win] needs-llvm-components: x86; plus 6 more.
- Representative FileCheck signals: `@c`; `call void (i32, ...)`; `@system`; `call void (i32, ...)`; `@efiapi`.
- Source size: 85 line(s); report generated for work item `group_007209` using only the listed source file.
