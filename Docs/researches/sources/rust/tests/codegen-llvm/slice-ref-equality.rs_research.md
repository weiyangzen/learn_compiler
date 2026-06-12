# Research: sources/rust/tests/codegen-llvm/slice-ref-equality.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises slice and string indexing or iterator optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `is_zero_slice_long`, `is_zero_slice_short`, `is_zero_array`, `eq_slice_of_nested_u8`, `eq_slice_of_i32`; the file contains 40 FileCheck assertion lines centered on `@is_zero_slice_long`, `i32 @{{bcmp|memcmp}}({{.+}})`, `CHECK-NEXT: ret i1 %[[EQ]]`, `@is_zero_slice_short`.

## Important APIs/Data Structures
- Named functions: `is_zero_slice_long`, `is_zero_slice_short`, `is_zero_array`, `eq_slice_of_nested_u8`, `eq_slice_of_i32`, `eq_slice_of_nonzero`, `eq_slice_of_option_of_nonzero`.
- Exported `#[no_mangle]` entry points: `is_zero_slice_long`, `is_zero_slice_short`, `is_zero_array`, `eq_slice_of_nested_u8`, `eq_slice_of_i32`, `eq_slice_of_nonzero`, `eq_slice_of_option_of_nonzero`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The functions build small slice, string, range, iterator, or pointer operations and return the result or mutate a destination; the interesting control-flow signal is whether bounds checks, panics, null checks, loop structure, or length arithmetic remain in the optimized IR.

## Dependencies
- Direct imports: `std::num::NonZero`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@is_zero_slice_long`, `i32 @{{bcmp|memcmp}}({{.+}})`, `CHECK-NEXT: ret i1 %[[EQ]]`, `@is_zero_slice_short`, `@is_zero_array`, `@eq_slice_of_nested_u8(`, `@eq_slice_of_i32(`, `@eq_slice_of_nonzero(`, plus 1 more.

## Risks
the main maintenance risk is accidental codegen drift from optimizer, ABI, or library implementation changes.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3 -Zmerge-functions=disabled`. FileCheck signal: 40 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
