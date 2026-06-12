# Research: sources/rust/tests/codegen-llvm/thread-local.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `get`, `set`, `get_aux`, `set_aux`; the file contains 18 FileCheck assertion lines centered on `@get`, `{{.*}} ptr @llvm.threadlocal.address.p0(ptr [[TLS]])`, `CHECK-NEXT: ret i32 [[RET_0]]`, `@set`.

## Important APIs/Data Structures
- Named functions: `get`, `set`, `get_aux`, `set_aux`.
- Exported `#[no_mangle]` entry points: `get`, `set`, `get_aux`, `set_aux`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.
- Intrinsic or LLVM names referenced: `llvm.threadlocal.address.p0`.

## Control Flow
The file exposes focused entry points through `get`, `set`, `get_aux`, `set_aux`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::cell::Cell`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; Windows/MSVC target-specific LLVM lowering.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@get`, `{{.*}} ptr @llvm.threadlocal.address.p0(ptr [[TLS]])`, `CHECK-NEXT: ret i32 [[RET_0]]`, `@set`, `CHECK-NEXT: ret void`, `@get_aux`, `{{.*}} ptr @llvm.threadlocal.address.p0(ptr [[TLS_AUX]])`, `CHECK-NEXT: ret i64 [[RET_1]]`, plus 1 more.

## Risks
the main maintenance risk is accidental codegen drift from optimizer, ABI, or library implementation changes.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3`; `aux-build:thread_local_aux.rs`; `ignore-windows FIXME(#134939)`; `ignore-wasm globals are used instead of thread locals`; `ignore-emscripten globals are used instead of thread locals`; `ignore-android does not use #[thread_local]`; `ignore-nto does not use #[thread_local]`. FileCheck signal: 18 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
