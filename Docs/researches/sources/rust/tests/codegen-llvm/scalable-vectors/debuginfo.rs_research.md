# Research: sources/rust/tests/codegen-llvm/scalable-vectors/debuginfo.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises AArch64 SVE scalable-vector ABI, intrinsic lowering, and debug-info coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `locals`; the file contains 37 FileCheck assertion lines.

## Important APIs/Data Structures
- Named functions: `locals`.
- Exported `#[no_mangle]` entry points: No named items beyond the crate-level test harness.
- Types, aliases, traits, or unions defined locally: `svbool_t`, `svint8_t`, `svuint8_t`, `svint16_t`, `svuint16_t`, `svint32_t`, `svuint32_t`, `svint64_t`, `svuint64_t`, `svfloat32_t`, `svfloat64_t`.

## Control Flow
The tests construct SVE-compatible wrapper values, pass them through exported functions, and rely on `target_feature` plus FileCheck labels to verify scalable-vector argument, return, tuple, or debug-info handling.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; AArch64 target support; AArch64 SVE target features and LLVM scalable-vector types.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The file has 37 check lines without a compact repeated token summary.

## Risks
LLVM-version-specific spellings must stay synchronized with upstream intrinsic signatures; target-gated directives are part of the contract and can hide regressions if relaxed accidentally; debug metadata checks are sensitive to LLVM DI representation changes.

## Test/Build Signals
Compiletest directives: `only-aarch64`; `only-linux`; `compile-flags: -Cdebuginfo=2 -Copt-level=0`; `revisions: POST-LLVM-22 PRE-LLVM-22`; `[PRE-LLVM-22] max-llvm-major-version: 21`; `[POST-LLVM-22] min-llvm-version: 22`. Nightly features enabled: `rustc_attrs`. FileCheck signal: 37 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
