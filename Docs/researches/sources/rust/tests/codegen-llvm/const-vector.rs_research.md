# Research: sources/rust/tests/codegen-llvm/const-vector.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for constant emission and optimization. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: This test checks that constants of SIMD type are passed as immediate vectors. We ensure that both vector representations (struct with fields and struct wrapping array) work. The following functions are required for the tests to ensure that they are called with a const vector

## Important APIs/data structures
- Compiletest directives: `revisions: OPT0 OPT0_S390X`, `[OPT0] ignore-s390x`, `[OPT0_S390X] only-s390x`, `[OPT0] compile-flags: -C no-prepopulate-passes -Copt-level=0`, `[OPT0_S390X] compile-flags: -C no-prepopulate-passes -Copt-level=0 -C target-cpu=z13`.
- Crate attributes: `crate_type = "lib"`, `feature(abi_unadjusted)`, `feature(const_trait_impl)`, `feature(repr_simd)`, `feature(rustc_attrs)`, `feature(simd_ffi)`, `feature(arm_target_feature)`, `feature(mips_target_feature)``, plus 2 more attribute(s).
- Use declarations and external crate links: `use minisimd::{PackedSimd as Simd, f32x2, i8x2}`.
- Declared Rust items: function `test_i8x2`, function `test_i8x2_two_args`, function `test_i8x2_mixed_args`, function `test_i8x2_arr`, function `test_f32x2`, function `test_f32x2_arr`, function `test_simd`, function `test_simd_unaligned`, function `do_call`.
- Foreign ABI declarations: extern "unadjusted" `test_i8x2`, extern "unadjusted" `test_i8x2_two_args`, extern "unadjusted" `test_i8x2_mixed_args`, extern "unadjusted" `test_i8x2_arr`, extern "unadjusted" `test_f32x2`, extern "unadjusted" `test_f32x2_arr`, extern "unadjusted" `test_simd`, extern "unadjusted" `test_simd_unaligned`.

## Control flow
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 10 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: revisions: OPT0 OPT0_S390X; [OPT0] ignore-s390x; [OPT0_S390X] only-s390x; [OPT0] compile-flags: -C no-prepopulate-passes -Copt-level=0; [OPT0_S390X] compile-flags: -C no-prepopulate-passes -Copt-level=0 -C target-cpu=z13.
- Representative FileCheck signals: `call void @test_i8x2(<2 x i8> <i8 32, i8 64>`; `call void @test_i8x2_two_args(<2 x i8> <i8 32, i8 64>, <2 x i8> <i8 8, i8 16>`; `call void @test_i8x2_mixed_args(<2 x i8> <i8 32, i8 64>, i32 43, <2 x i8> <i8 8, i8 16>`; `call void @test_i8x2_arr(<2 x i8> <i8 32, i8 64>`; `call void @test_f32x2(<2 x float> <float {{0x3FD47AE140000000|3.200000e-01}}, float {{0x3FE47AE140000000|6.400...`.
- Source size: 81 line(s); report generated for work item `group_007209` using only the listed source file.
