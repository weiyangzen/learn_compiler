# Research: sources/rust/tests/codegen-llvm/dllimports/main.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, Windows dllimport linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: This test is for *-windows-msvc only. Check that external symbols coming from foreign dylibs are adorned with 'dllimport', whereas symbols coming from foreign staticlibs are not. (RFC-1717)

## Important APIs/data structures
- Compiletest directives: `only-windows`, `ignore-gnu`, `aux-build:dummy.rs`, `aux-build:wrapper.rs`.
- Use declarations and external crate links: `extern crate wrapper`.
- Declared Rust items: function `dylib_func1`, function `static_func1`, function `main`, constant/static `dylib_global1`, constant/static `static_global1`.
- Foreign ABI declarations: extern "C" `dylib_func1`, extern "C" `static_func1`.

## Control flow
- A `main` function forces construction or use of the values whose IR/debug metadata is under test.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Participates in an auxiliary-crate scenario; sibling files and `aux-build` directives define the cross-crate inputs.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 8 FileCheck assertion line(s), making comments an executable part of the test contract.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: only-windows; ignore-gnu; aux-build:dummy.rs; aux-build:wrapper.rs.
- Representative FileCheck signals: `@dylib_global1 = external dllimport local_unnamed_addr global i32`; `@dylib_global2 = external dllimport local_unnamed_addr global i32`; `@static_global1 = external local_unnamed_addr global i32`; `@static_global2 = external local_unnamed_addr global i32`; `declare dllimport noundef i32 @dylib_func1(i32 noundef)`.
- Source size: 43 line(s); report generated for work item `group_007209` using only the listed source file.
