# Research: sources/rust/tests/codegen-llvm/sparc-struct-abi.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises platform ABI lowering coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `structbool`, `structboolfloat`, `structboolfloat_input`, `structshortdouble`, `structshortdouble_input`; the file contains 19 FileCheck assertion lines centered on `CHECK-NEXT: ret i64 72057594037927936`, `CHECK-NEXT: ret { i32, float } { i32 16777216, float {{0x40091EB860000`, `CHECK-NEXT: ret { i64, double } { i64 34621422135410688, double 3.1400`, `CHECK-NEXT: ret { float, i32, i64, float, i32 } { float {{0x3FB99999A0`.

## Important APIs/Data Structures
- Named functions: `structbool`, `structboolfloat`, `structboolfloat_input`, `structshortdouble`, `structshortdouble_input`, `structfloatlongfloat`, `structnestestructs`.
- Exported `#[no_mangle]` entry points: `structbool`, `structboolfloat`, `structboolfloat_input`, `structshortdouble`, `structshortdouble_input`, `structfloatlongfloat`, `structnestestructs`.
- Types, aliases, traits, or unions defined locally: `Bool`, `BoolFloat`, `ShortDouble`, `FloatLongFloat`, `FloatFloat`, `NestedStructs`.

## Control Flow
The file exposes focused entry points through `structbool`, `structboolfloat`, `structboolfloat_input`, `structshortdouble`, `structshortdouble_input`, `structfloatlongfloat`, plus 1 more. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `minicore::*`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; SPARC target ABI support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `CHECK-NEXT: ret i64 72057594037927936`, `CHECK-NEXT: ret { i32, float } { i32 16777216, float {{0x40091EB860000000|3.140000e\+00}} }`, `CHECK-NEXT: ret { i64, double } { i64 34621422135410688, double 3.140000e+00 }`, `CHECK-NEXT: ret { float, i32, i64, float, i32 } { float {{0x3FB99999A0000000|1.000000e-01}}, i32 undef, i64 123, float {{0x40091EB860000000|3.140000e\+00}}, i32 undef }`, `CHECK-NEXT: ret { float, float, float, float } { float {{0x3FB99999A0000000|1.000000e-01}}, float {{0x3FF19999A0000000|1.100000e\+00}}, float {{0x40019999A0000000|2.200000e\+00}}, float {{0x400A666660000000|3.300000e\+00}} }`.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `add-minicore`; `compile-flags: -Copt-level=3 --target=sparc64-unknown-linux-gnu --crate-type=rlib`; `needs-llvm-components: sparc`. Nightly features enabled: `no_core`, `lang_items`. FileCheck signal: 19 `CHECK` lines validate the emitted LLVM IR.
