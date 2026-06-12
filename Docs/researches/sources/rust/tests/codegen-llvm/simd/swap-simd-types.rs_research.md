# Research: sources/rust/tests/codegen-llvm/simd/swap-simd-types.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises SIMD representation, layout, ABI, and optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `swap_single_m256`, `swap_m256_slice`, `swap_bytes32`; the file contains 12 FileCheck assertion lines centered on `@swap_single_m256`, `@swap_m256_slice`, `@swap_bytes32`.

## Important APIs/Data Structures
- Named functions: `swap_single_m256`, `swap_m256_slice`, `swap_bytes32`.
- Exported `#[no_mangle]` entry points: `swap_single_m256`, `swap_m256_slice`, `swap_bytes32`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The file exposes focused entry points through `swap_single_m256`, `swap_m256_slice`, `swap_bytes32`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::mem::swap`, `core::arch::x86_64::__m256`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@swap_single_m256`, `@swap_m256_slice`, `@swap_bytes32`.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3 -C target-feature=+avx`; `only-x86_64`. FileCheck signal: 12 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
