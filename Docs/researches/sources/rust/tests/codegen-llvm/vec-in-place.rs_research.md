# Research: sources/rust/tests/codegen-llvm/vec-in-place.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises Vec and VecDeque allocation, iteration, and bounds-codegen coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `vec_iterator_cast_primitive`, `vec_iterator_cast_wrapper`, `vec_iterator_cast_signed`, `vec_iterator_cast_signed_nested`, `vec_iterator_cast_unwrap`; the file contains 63 FileCheck assertion lines centered on `@vec_iterator_cast_primitive`, `llvm.assume`, `@vec_iterator_cast_wrapper`, `@vec_iterator_cast_signed`.

## Important APIs/Data Structures
- Named functions: `vec_iterator_cast_primitive`, `vec_iterator_cast_wrapper`, `vec_iterator_cast_signed`, `vec_iterator_cast_signed_nested`, `vec_iterator_cast_unwrap`, `vec_iterator_cast_aggregate`, `vec_iterator_cast_deaggregate_tra`, `vec_iterator_cast_deaggregate_fold`, `vec_iterator_cast_unwrap_drop`, `vec_iterator_cast_wrap_drop`.
- Exported `#[no_mangle]` entry points: `vec_iterator_cast_primitive`, `vec_iterator_cast_wrapper`, `vec_iterator_cast_signed`, `vec_iterator_cast_signed_nested`, `vec_iterator_cast_unwrap`, `vec_iterator_cast_aggregate`, `vec_iterator_cast_deaggregate_tra`, `vec_iterator_cast_deaggregate_fold`, `vec_iterator_cast_unwrap_drop`, `vec_iterator_cast_wrap_drop`.
- Types, aliases, traits, or unions defined locally: `Wrapper`, `Foo`, `Bar`, `Baz`.
- Intrinsic or LLVM names referenced: `llvm.assume`.

## Control Flow
The test drives a compact Vec or VecDeque operation sequence and checks whether allocation, reserve, iteration, drop, or panic paths are preserved, removed, or annotated as expected.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@vec_iterator_cast_primitive`, `llvm.assume`, `@vec_iterator_cast_wrapper`, `@vec_iterator_cast_signed`, `@vec_iterator_cast_signed_nested`, `@vec_iterator_cast_unwrap`, `@vec_iterator_cast_aggregate`, `@vec_iterator_cast_deaggregate_tra`, plus 4 more.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `ignore-std-debug-assertions (FIXME: checks for call detect scoped noalias metadata)`; `compile-flags: -Copt-level=3 -Z merge-functions=disabled`. FileCheck signal: 63 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
