# Research: sources/rust/tests/codegen-llvm/slice-iter-nonnull.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises slice and string indexing or iterator optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `slice_iter_next`, `slice_iter_next_back`, `slice_iter_new`, `slice_iter_mut_new`, `slice_iter_is_empty`; the file contains 62 FileCheck assertion lines centered on `@slice_iter_next(`, `@slice_iter_next_back(`, `@slice_iter_new`, `@slice_iter_mut_new`.

## Important APIs/Data Structures
- Named functions: `slice_iter_next`, `slice_iter_next_back`, `slice_iter_new`, `slice_iter_mut_new`, `slice_iter_is_empty`, `slice_iter_len`.
- Exported `#[no_mangle]` entry points: `slice_iter_next`, `slice_iter_next_back`, `slice_iter_new`, `slice_iter_mut_new`, `slice_iter_is_empty`, `slice_iter_len`.
- Types, aliases, traits, or unions defined locally: `is`.
- Intrinsic or LLVM names referenced: `llvm.assume`.

## Control Flow
The functions build small slice, string, range, iterator, or pointer operations and return the result or mutate a destination; the interesting control-flow signal is whether bounds checks, panics, null checks, loop structure, or length arithmetic remain in the optimized IR.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@slice_iter_next(`, `@slice_iter_next_back(`, `@slice_iter_new`, `@slice_iter_mut_new`, `@slice_iter_is_empty`, `CHECK: ret i1 %[[RET]]`, `@slice_iter_len`.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3`; `needs-deterministic-layouts`. Nightly features enabled: `exact_size_is_empty`. FileCheck signal: 62 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
