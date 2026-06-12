# Research: sources/rust/src/tools/miri/tests/pass/intrinsics/fmuladd_nondeterministic.rs

## Purpose
This file is a self-contained Miri pass test focused on floating multiply-add intrinsic nondeterminism. Within the listed subset it contributes coverage for compiler intrinsic behavior under interpretation, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: It is unspecified whether the following operation is fused or not. The following evaluates to 0.0 if unfused, and nonzero (-1.66e-18) if fused. It is unspecified whether the following operation is fused or not. The

## Important APIs/Data Structures
- Public or local functions exercised: no helper functions beyond `main`.
- Local data structures: structs none; enums none; traits none.
- Imported APIs: `use std::intrinsics::simd::simd_relaxed_fma`, `use std::intrinsics::{fmuladdf32, fmuladdf64}`, `use std::simd::prelude::*`, `use utils::check_nondet`.
- Semantics touched by the code include `unsafe`.

## Control Flow
`main` drives the test by invoking or constructing `check_nondet`, `black_box`, `nonzero`, `fmuladdf64`, `fmuladdf32`, `splat`, `simd_relaxed_fma`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
All behavior is expressed inline, so any failure maps directly to the file-level scenario.

## Dependencies
The source declares other directives `#![feature(core_intrinsics, portable_simd)]`; `#[path = "../../utils/mod.rs"]`.
Runtime dependencies are only the Rust standard library and the Miri compiletest harness. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
