# Research: sources/rust/src/tools/miri/tests/pass/float.rs

## Purpose
This file is a self-contained Miri pass test focused on floating-point arithmetic, NaN, and rounding behavior. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: / Error tolerance in ULP. / Miri adds 4 ULP of errors itself, and we allow for 4 additional ULP of host float error. / Compare the two floats, allowing for $ulp many ULPs of error.

## Important APIs/Data Structures
- Public or local functions exercised: `to_bits`, `to_bits`, `cast`, `cast_unchecked`, `cast`, `cast_unchecked`, `test_both_cast`, `assert_eq`, `assert_eq_msg`, `assert_biteq`, plus 35 more.
- Local data structures: structs none; enums none; traits `Float`, `FloatToInt`.
- Static/constant state: statics none; consts `ERR_TOLERANCE`, `F16_SNAN`, `F32_SNAN`, `F64_SNAN`, `F128_SNAN`, `BITS`, `EXPONENT_BITS`, `SIGNIFICAND_BITS`, `EXPONENT_SAT`, `EXPONENT_BIAS`, plus 6 more.
- Macros defined locally: `assert_approx_eq`, `impl_float`, `float_to_int`, `test_ftoi_itof`, `test_ftof`, `test`, `common_fptoi_tests`, `fptoui_tests`, `fixed_atan2_cases`, `test_operations_f`.
- Imported APIs: `use std::any::type_name`, `use std::cmp::min`, `use std::f16::consts as f16_consts`, `use std::f32::consts as f32_consts`, `use std::f64::consts as f64_consts`, `use std::f128::consts as f128_consts`, `use std::fmt::{Debug, Display, LowerHex}`, `use std::hint::black_box`, `use utils::check_nondet`, `use std::$float_type::consts::{PI, FRAC_PI_2, FRAC_PI_4}`, plus 2 more.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `panic`, `Ordering`, `extern "C"`, `transmute`, `repr`.

## Control Flow
`main` drives the test by invoking or constructing `basic`, `casts`, `more_casts`, `ops`, `nan_casts`, `rounding`, `mul_add`, `libm`, `test_fast`, `test_algebraic`, plus 6 more. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 45 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares other directives `#![feature(stmt_expr_attributes)]`; `#![feature(float_erf)]`; `#![feature(float_gamma)]`; `#![feature(core_intrinsics)]`; `#![feature(f128)]`; `#![feature(f16)]`.
Runtime dependencies are `std::sync::atomic` memory-ordering primitives; Rust ABI lowering and C ABI call handling; raw pointer, metadata, and provenance operations. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
