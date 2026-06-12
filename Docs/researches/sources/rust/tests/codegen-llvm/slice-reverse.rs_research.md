# Research: sources/rust/tests/codegen-llvm/slice-reverse.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises slice and string indexing or iterator optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `slice_reverse_u8`, `slice_reverse_i32`; the file contains 12 FileCheck assertion lines centered on `@slice_reverse_u8`, `panic_bounds_check`, `@slice_reverse_i32`.

## Important APIs/Data Structures
- Named functions: `slice_reverse_u8`, `slice_reverse_i32`.
- Exported `#[no_mangle]` entry points: `slice_reverse_u8`, `slice_reverse_i32`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The functions build small slice, string, range, iterator, or pointer operations and return the result or mutate a destination; the interesting control-flow signal is whether bounds checks, panics, null checks, loop structure, or length arithmetic remain in the optimized IR.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@slice_reverse_u8`, `panic_bounds_check`, `@slice_reverse_i32`.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3`; `only-x86_64`; `ignore-std-debug-assertions (debug assertions prevent generating shufflevector)`. FileCheck signal: 12 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
