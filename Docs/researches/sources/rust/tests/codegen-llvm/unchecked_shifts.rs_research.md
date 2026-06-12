# Research: sources/rust/tests/codegen-llvm/unchecked_shifts.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `unchecked_shl_unsigned_same`, `unchecked_shl_unsigned_smaller`, `unchecked_shl_unsigned_bigger`, `unchecked_shr_signed_same`, `unchecked_shr_signed_smaller`; the file contains 42 FileCheck assertion lines centered on `@unchecked_shl_unsigned_same`, `@unchecked_shl_unsigned_smaller`, `@unchecked_shl_unsigned_bigger`, `@unchecked_shr_signed_same`.

## Important APIs/Data Structures
- Named functions: `unchecked_shl_unsigned_same`, `unchecked_shl_unsigned_smaller`, `unchecked_shl_unsigned_bigger`, `unchecked_shr_signed_same`, `unchecked_shr_signed_smaller`, `unchecked_shr_signed_bigger`, `unchecked_shr_u128_i8`, `unchecked_shl_i128_u8`, `unchecked_shl_u8_i128`, `unchecked_shr_i8_u128`.
- Exported `#[no_mangle]` entry points: `unchecked_shl_unsigned_same`, `unchecked_shl_unsigned_smaller`, `unchecked_shl_unsigned_bigger`, `unchecked_shr_signed_same`, `unchecked_shr_signed_smaller`, `unchecked_shr_signed_bigger`, `unchecked_shr_u128_i8`, `unchecked_shl_i128_u8`, `unchecked_shl_u8_i128`, `unchecked_shr_i8_u128`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.
- Intrinsic or LLVM names referenced: `std::intrinsics::unchecked_shr`, `std::intrinsics::unchecked_shl`.

## Control Flow
The file exposes focused entry points through `unchecked_shl_unsigned_same`, `unchecked_shl_unsigned_smaller`, `unchecked_shl_unsigned_bigger`, `unchecked_shr_signed_same`, `unchecked_shr_signed_smaller`, `unchecked_shr_signed_bigger`, plus 4 more. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; nightly intrinsic APIs.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@unchecked_shl_unsigned_same`, `@unchecked_shl_unsigned_smaller`, `@unchecked_shl_unsigned_bigger`, `@unchecked_shr_signed_same`, `@unchecked_shr_signed_smaller`, `@unchecked_shr_signed_bigger`, `@unchecked_shr_u128_i8`, `@unchecked_shl_i128_u8`, plus 2 more.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes`. Nightly features enabled: `core_intrinsics`. FileCheck signal: 42 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
