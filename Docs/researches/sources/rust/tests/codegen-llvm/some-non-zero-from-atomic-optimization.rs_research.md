# Research: sources/rust/tests/codegen-llvm/some-non-zero-from-atomic-optimization.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `some_non_zero_from_atomic_get`, `some_non_zero_from_atomic_get2`; the file contains 3 FileCheck assertion lines centered on `define {{.*}} i64 @some_non_zero_from_atomic_get2() {{.*}} {`.

## Important APIs/Data Structures
- Named functions: `some_non_zero_from_atomic_get`, `some_non_zero_from_atomic_get2`.
- Exported `#[no_mangle]` entry points: `some_non_zero_from_atomic_get`, `some_non_zero_from_atomic_get2`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.
- Intrinsic or LLVM names referenced: `llvm.assume`.

## Control Flow
The file exposes focused entry points through `some_non_zero_from_atomic_get`, `some_non_zero_from_atomic_get2`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::num::NonZeroUsize`, `std::sync::atomic::AtomicUsize`, `std::sync::atomic::Ordering::Relaxed`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `define {{.*}} i64 @some_non_zero_from_atomic_get2() {{.*}} {`.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -O`; `compile-flags: -Zmerge-functions=disabled`; `only-64bit`. FileCheck signal: 3 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
