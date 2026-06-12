# Research: sources/rust/src/tools/miri/tests/pass/float_nan.rs

## Purpose
This file is a self-contained Miri pass test focused on floating-point arithmetic, NaN, and rounding behavior. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: This test's runtime explodes if the GC interval is set to 1 (which we do in CI), so we override it internally back to the default frequency. -- f32 support

## Important APIs/Data Structures
- Public or local functions exercised: `ldexp`, `ldexp`, `from`, `u32_ones`, `fmt`, `nan`, `as_f32`, `from`, `u64_ones`, `fmt`, plus 6 more.
- Local data structures: structs `F32`, `F64`; enums `Sign`, `NaNKind`; traits none.
- Static/constant state: statics none; consts `F32_SIGN_BIT`, `F32_EXP`, `F32_MANTISSA`, `F32_NAN_PAYLOAD`, `F64_SIGN_BIT`, `F64_EXP`, `F64_MANTISSA`, `F64_NAN_PAYLOAD`.
- Imported APIs: `use std::fmt`, `use std::hint::black_box`, `use utils::check_all_outcomes`, `use Sign::*`, `use NaNKind::*`, `use std::intrinsics::simd::*`, `use std::simd::*`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `extern "C"`, `repr`.

## Control Flow
`main` drives the test by invoking or constructing `test_f32`, `test_f64`, `test_casts`, `test_simd`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 16 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares compile flags `//@compile-flags: -Zmiri-provenance-gc=10000`; other directives `#![feature(float_gamma, portable_simd, core_intrinsics)]`; `#[path = "../utils/mod.rs"]`; `#[derive(Clone, Copy, Debug, PartialEq, Eq)]`; `#[derive(Clone, Copy, Debug, PartialEq, Eq)]`; `#[repr(C)]`; `#[derive(Copy, Clone, Eq, PartialEq, Hash)]`.
Runtime dependencies are Rust ABI lowering and C ABI call handling. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
