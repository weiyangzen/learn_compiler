# Research: sources/rust/tests/codegen-llvm/vec-iter.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises Vec and VecDeque allocation, iteration, and bounds-codegen coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `vec_iter_len_nonnull`, `vec_iter_is_empty_nonnull`, `vec_iter_next_nonnull`, `vec_iter_next_back_nonnull`; the file contains 33 FileCheck assertion lines centered on `@vec_iter_len_nonnull`, `@vec_iter_is_empty_nonnull`, `@vec_iter_next_nonnull`, `@vec_iter_next_back_nonnull`.

## Important APIs/Data Structures
- Named functions: `vec_iter_len_nonnull`, `vec_iter_is_empty_nonnull`, `vec_iter_next_nonnull`, `vec_iter_next_back_nonnull`.
- Exported `#[no_mangle]` entry points: `vec_iter_len_nonnull`, `vec_iter_is_empty_nonnull`, `vec_iter_next_nonnull`, `vec_iter_next_back_nonnull`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The test drives a compact Vec or VecDeque operation sequence and checks whether allocation, reserve, iteration, drop, or panic paths are preserved, removed, or annotated as expected.

## Dependencies
- Direct imports: `std::vec`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@vec_iter_len_nonnull`, `@vec_iter_is_empty_nonnull`, `@vec_iter_next_nonnull`, `@vec_iter_next_back_nonnull`.

## Risks
the main maintenance risk is accidental codegen drift from optimizer, ABI, or library implementation changes.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3`. Nightly features enabled: `exact_size_is_empty`. FileCheck signal: 33 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
