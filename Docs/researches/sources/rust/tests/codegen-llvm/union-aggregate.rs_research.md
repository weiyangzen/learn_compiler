# Research: sources/rust/tests/codegen-llvm/union-aggregate.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `make_mu_bool`, `make_mu_bool_uninit`, `make_mu_ref`, `make_mu_ref_uninit`, `make_mu_str`; the file contains 37 FileCheck assertion lines centered on `i8 @make_mu_bool(i1 zeroext %x)`, `CHECK-NEXT: ret i8 %[[WIDER]]`, `i8 @make_mu_bool_uninit()`, `CHECK-NEXT: ret i8 undef`.

## Important APIs/Data Structures
- Named functions: `make_mu_bool`, `make_mu_bool_uninit`, `make_mu_ref`, `make_mu_ref_uninit`, `make_mu_str`, `make_mu_str_uninit`, `make_mu_pair`, `make_mu_pair_uninit`, `make_mu_simd`, `make_mu_simd_uninit`.
- Exported `#[no_mangle]` entry points: `make_mu_bool`, `make_mu_bool_uninit`, `make_mu_ref`, `make_mu_ref_uninit`, `make_mu_str`, `make_mu_str_uninit`, `make_mu_pair`, `make_mu_pair_uninit`, `make_mu_simd`, `make_mu_simd_uninit`.
- Types, aliases, traits, or unions defined locally: `MU`, `I32X32`.

## Control Flow
The file exposes focused entry points through `make_mu_bool`, `make_mu_bool_uninit`, `make_mu_ref`, `make_mu_ref_uninit`, `make_mu_str`, `make_mu_str_uninit`, plus 4 more. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::cmp::Ordering`, `std::num::NonZero`, `std::ptr::NonNull`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `i8 @make_mu_bool(i1 zeroext %x)`, `CHECK-NEXT: ret i8 %[[WIDER]]`, `i8 @make_mu_bool_uninit()`, `CHECK-NEXT: ret i8 undef`, `ptr @make_mu_ref(ptr align 2 %x)`, `CHECK-NEXT: ret ptr %x`, `ptr @make_mu_ref_uninit()`, `CHECK-NEXT: ret ptr undef`, plus 11 more.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=0 -Cno-prepopulate-passes`; `only-64bit`. Nightly features enabled: `transparent_unions`, `repr_simd`. FileCheck signal: 37 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
