# Research: sources/rust/tests/codegen-llvm/slice-indexing.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises slice and string indexing or iterator optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `index_by_range`, `get_unchecked_by_range`, `index_mut_by_range`, `get_unchecked_mut_by_range`, `str_index_by_range`; the file contains 27 FileCheck assertion lines centered on `@index_by_range(`, `@get_unchecked_by_range(`, `@index_mut_by_range(`, `@get_unchecked_mut_by_range(`.

## Important APIs/Data Structures
- Named functions: `index_by_range`, `get_unchecked_by_range`, `index_mut_by_range`, `get_unchecked_mut_by_range`, `str_index_by_range`, `str_get_unchecked_by_range`, `str_index_mut_by_range`, `str_get_unchecked_mut_by_range`, `slice_repeated_indexing`, `slice_repeated_indexing_coalesced`.
- Exported `#[no_mangle]` entry points: `index_by_range`, `get_unchecked_by_range`, `index_mut_by_range`, `get_unchecked_mut_by_range`, `str_index_by_range`, `str_get_unchecked_by_range`, `str_index_mut_by_range`, `str_get_unchecked_mut_by_range`, `slice_repeated_indexing`, `slice_repeated_indexing_coalesced`.
- Types, aliases, traits, or unions defined locally: `of`.

## Control Flow
The functions build small slice, string, range, iterator, or pointer operations and return the result or mutate a destination; the interesting control-flow signal is whether bounds checks, panics, null checks, loop structure, or length arithmetic remain in the optimized IR.

## Dependencies
- Direct imports: `std::ops::Range`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@index_by_range(`, `@get_unchecked_by_range(`, `@index_mut_by_range(`, `@get_unchecked_mut_by_range(`, `@str_index_by_range(`, `@str_get_unchecked_by_range(`, `@str_index_mut_by_range(`, `@str_get_unchecked_mut_by_range(`, plus 3 more.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3`; `only-64bit (because the LLVM type of i64 for usize shows up)`. FileCheck signal: 27 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
