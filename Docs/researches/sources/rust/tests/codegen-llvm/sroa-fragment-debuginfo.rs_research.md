# Research: sources/rust/tests/codegen-llvm/sroa-fragment-debuginfo.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `extra`, `zst`; the file contains 13 FileCheck assertion lines.

## Important APIs/Data Structures
- Named functions: `extra`, `zst`.
- Exported `#[no_mangle]` entry points: `extra`, `zst`.
- Types, aliases, traits, or unions defined locally: `ExtraSlice`, `Zst`, `ZstSlice`.

## Control Flow
The file exposes focused entry points through `extra`, `zst`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The file has 13 check lines without a compact repeated token summary.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally; debug metadata checks are sensitive to LLVM DI representation changes.

## Test/Build Signals
Compiletest directives: `compile-flags: -g -Zmir-opt-level=0 -Zmir-enable-passes=+ScalarReplacementOfAggregates`; `compile-flags: -Cno-prepopulate-passes`; `only-x86_64`. FileCheck signal: 13 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
