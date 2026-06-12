# Research: sources/rust/tests/codegen-llvm/transmute-scalar.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `f32_to_bits`, `bool_to_byte`, `byte_to_bool`, `ptr_to_ptr`, `ptr_to_int`; the file contains 39 FileCheck assertion lines centered on `define{{.*}}i32 @f32_to_bits(float %x)`, `CHECK-NEXT: ret i32 %_0`, `define{{.*}}i8 @bool_to_byte(i1 zeroext %b)`, `CHECK-NEXT: ret i8 %_0`.

## Important APIs/Data Structures
- Named functions: `f32_to_bits`, `bool_to_byte`, `byte_to_bool`, `ptr_to_ptr`, `ptr_to_int`, `int_to_ptr`, `bool_to_fake_bool_signed`, `fake_bool_signed_to_bool`, `bool_to_fake_bool_unsigned`, `fake_bool_unsigned_to_bool`, `single_element_simd_to_scalar`, `scalar_to_single_element_simd`.
- Exported `#[no_mangle]` entry points: `f32_to_bits`, `bool_to_byte`, `byte_to_bool`, `ptr_to_ptr`, `ptr_to_int`, `int_to_ptr`, `bool_to_fake_bool_signed`, `fake_bool_signed_to_bool`, `bool_to_fake_bool_unsigned`, `fake_bool_unsigned_to_bool`, `single_element_simd_to_scalar`, `scalar_to_single_element_simd`.
- Types, aliases, traits, or unions defined locally: `FakeBoolSigned`, `FakeBoolUnsigned`, `S`, `is`.

## Control Flow
The file exposes focused entry points through `f32_to_bits`, `bool_to_byte`, `byte_to_bool`, `ptr_to_ptr`, `ptr_to_int`, `int_to_ptr`, plus 6 more. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `minicore::*`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `define{{.*}}i32 @f32_to_bits(float %x)`, `CHECK-NEXT: ret i32 %_0`, `define{{.*}}i8 @bool_to_byte(i1 zeroext %b)`, `CHECK-NEXT: ret i8 %_0`, `define{{.*}}zeroext i1 @byte_to_bool(i8{{.*}} %byte)`, `CHECK-NEXT: ret i1 %_0`, `define{{.*}}ptr @ptr_to_ptr(ptr %p)`, `CHECK: ret ptr %p`, plus 11 more.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `add-minicore`; `compile-flags: -C opt-level=0 -C no-prepopulate-passes --target=x86_64-unknown-linux-gnu`; `needs-llvm-components: x86`. Nightly features enabled: `no_core`, `repr_simd`. FileCheck signal: 39 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
