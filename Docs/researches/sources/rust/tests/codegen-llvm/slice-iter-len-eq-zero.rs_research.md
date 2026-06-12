# Research: sources/rust/tests/codegen-llvm/slice-iter-len-eq-zero.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises slice and string indexing or iterator optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `slice_iter_len_eq_zero`, `slice_iter_len_eq_zero_ref`, `slice_zst_iter_len_eq_zero`, `slice_zst_iter_len_eq_zero_ref`, `array_into_iter_len_eq_zero`; the file contains 25 FileCheck assertion lines centered on `@slice_iter_len_eq_zero`, `CHECK: ret i1 %[[RET]]`, `@slice_iter_len_eq_zero_ref`, `@slice_zst_iter_len_eq_zero`.

## Important APIs/Data Structures
- Named functions: `slice_iter_len_eq_zero`, `slice_iter_len_eq_zero_ref`, `slice_zst_iter_len_eq_zero`, `slice_zst_iter_len_eq_zero_ref`, `array_into_iter_len_eq_zero`.
- Exported `#[no_mangle]` entry points: `slice_iter_len_eq_zero`, `slice_iter_len_eq_zero_ref`, `slice_zst_iter_len_eq_zero`, `slice_zst_iter_len_eq_zero_ref`, `array_into_iter_len_eq_zero`.
- Types, aliases, traits, or unions defined locally: `MyZST`, `Demo`.

## Control Flow
The functions build small slice, string, range, iterator, or pointer operations and return the result or mutate a destination; the interesting control-flow signal is whether bounds checks, panics, null checks, loop structure, or length arithmetic remain in the optimized IR.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@slice_iter_len_eq_zero`, `CHECK: ret i1 %[[RET]]`, `@slice_iter_len_eq_zero_ref`, `@slice_zst_iter_len_eq_zero`, `@slice_zst_iter_len_eq_zero_ref`, `@array_into_iter_len_eq_zero`, `CHECK: ret i1 %_0`.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3`; `needs-deterministic-layouts (opposite scalar pair orders breaks it)`. FileCheck signal: 25 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
