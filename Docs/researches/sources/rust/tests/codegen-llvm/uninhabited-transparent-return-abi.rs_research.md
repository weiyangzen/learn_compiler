# Research: sources/rust/tests/codegen-llvm/uninhabited-transparent-return-abi.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises platform ABI lowering coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `test_uninhabited_ret_by_ref`, `test_uninhabited_ret_by_ref_with_arg`; the file contains 10 FileCheck assertion lines centered on `@test_uninhabited_ret_by_ref`, `void @llvm.lifetime.start.p0({{(i64 24, )?}}ptr nonnull %_1)`, `void @opaque({{.*}} sret([24 x i8]) {{.*}} %_1) #2`, `@test_uninhabited_ret_by_ref_with_arg`.

## Important APIs/Data Structures
- Named functions: `opaque`, `opaque_with_arg`, `test_uninhabited_ret_by_ref`, `test_uninhabited_ret_by_ref_with_arg`.
- Exported `#[no_mangle]` entry points: `test_uninhabited_ret_by_ref`, `test_uninhabited_ret_by_ref_with_arg`.
- Types, aliases, traits, or unions defined locally: `Void`, `NoReturn`, `Large`.
- Intrinsic or LLVM names referenced: `llvm.lifetime.start.p0`.

## Control Flow
The file exposes focused entry points through `test_uninhabited_ret_by_ref`, `test_uninhabited_ret_by_ref_with_arg`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@test_uninhabited_ret_by_ref`, `void @llvm.lifetime.start.p0({{(i64 24, )?}}ptr nonnull %_1)`, `void @opaque({{.*}} sret([24 x i8]) {{.*}} %_1) #2`, `@test_uninhabited_ret_by_ref_with_arg`, `void @llvm.lifetime.start.p0({{(i64 24, )?}}ptr nonnull %_2)`, `void @opaque_with_arg({{.*}} sret([24 x i8]) {{.*}} %_2, i32 noundef{{( signext)?}} %rsi) #2`.

## Risks
unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3`. FileCheck signal: 10 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
