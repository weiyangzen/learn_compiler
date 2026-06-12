# Research: sources/rust/tests/codegen-llvm/vec-calloc.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises Vec and VecDeque allocation, iteration, and bounds-codegen coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `vec_zero_bytes`, `vec_one_bytes`, `vec_zero_scalar`, `vec_one_scalar`, `vec_zero_rgb48`; the file contains 104 FileCheck assertion lines centered on `@vec_zero_bytes`, `{{.*}}alloc::vec::from_elem`, `{{.*}}reserve`, `{{.*}}__rust_alloc(`.

## Important APIs/Data Structures
- Named functions: `vec_zero_bytes`, `vec_one_bytes`, `vec_zero_scalar`, `vec_one_scalar`, `vec_zero_rgb48`, `vec_zero_array_16`, `vec_zero_tuple`, `vec_non_zero_tuple`, `vec_option_bool`, `vec_option_i32`, `vec_array`.
- Exported `#[no_mangle]` entry points: `vec_zero_bytes`, `vec_one_bytes`, `vec_zero_scalar`, `vec_one_scalar`, `vec_zero_rgb48`, `vec_zero_array_16`, `vec_zero_tuple`, `vec_non_zero_tuple`, `vec_option_bool`, `vec_option_i32`, `vec_array`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.
- Intrinsic or LLVM names referenced: `llvm.memset`.

## Control Flow
The test drives a compact Vec or VecDeque operation sequence and checks whether allocation, reserve, iteration, drop, or panic paths are preserved, removed, or annotated as expected.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@vec_zero_bytes`, `{{.*}}alloc::vec::from_elem`, `{{.*}}reserve`, `{{.*}}__rust_alloc(`, `{{.*}}llvm.memset`, `{{.*}}__rust_alloc_zeroed(`, `CHECK: ret void`, `@vec_one_bytes`, plus 10 more.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3 -Z merge-functions=disabled`; `only-x86_64`. FileCheck signal: 104 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
