# Research: sources/rust/tests/codegen-llvm/instrument-coverage/testprog.rs

## Purpose

`sources/rust/tests/codegen-llvm/instrument-coverage/testprog.rs` is a Rust `codegen-llvm` test for LLVM coverage instrumentation and coverage-disabled behavior. Local comments add context: ignore-tidy-linelength Check for metadata, variables, declarations, and function definitions injected It is driven by compile flags `-Zno-profiler-runtime`; `-Cinstrument-coverage -Copt-level=0`; revisions `LINUX DARWIN WIN`.

## Important APIs and Data Structures

Declared items: `fn will_be_called`, `fn will_not_be_called`, `fn print`, `fn wrap_with`, `fn main`. Checked LLVM symbols include `__llvm_coverage_mapping`, `__covrec_`, `__profc__R`, `__profd__R`, `__llvm_prf_nm`, `llvm.used`, `_R`, `llvm.instrprof.increment`, `__llvm_profile_runtime`. The test contains 28 FileCheck directives (CHECK-SAME: 11, CHECK: 10, WIN-NEXT: 3, CHECK-DAG: 2, CHECK-NEXT: 1, CHECK-NOT: 1).

## Control Flow

The harness compiles exported or internal functions such as `will_be_called`, `will_not_be_called`, `print`, `wrap_with`, `main`. Notable control-flow constructs or call sites include `for`, `if`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Zno-profiler-runtime; -Cinstrument-coverage -Copt-level=0 LLVM source-based coverage instrumentation

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It includes an entry-point path so host/runtime setup or whole-program instrumentation can be checked.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `edition: 2021`; `compile-flags: -Zno-profiler-runtime`; `compile-flags: -Cinstrument-coverage -Copt-level=0`; `revisions: LINUX DARWIN WIN`; `[LINUX] only-linux`; `[LINUX] filecheck-flags: -DINSTR_PROF_DATA=__llvm_prf_data`; `[LINUX] filecheck-flags: -DINSTR_PROF_NAME=__llvm_prf_names`; `[LINUX] filecheck-flags: -DINSTR_PROF_CNTS=__llvm_prf_cnts`; `[LINUX] filecheck-flags: -DINSTR_PROF_COVMAP=__llvm_covmap`; `[LINUX] filecheck-flags: -DINSTR_PROF_COVFUN=__llvm_covfun`; `[LINUX] filecheck-flags: '-DCOMDAT_IF_SUPPORTED=, comdat'`; `[DARWIN] only-apple`; plus 13 more. FileCheck validates 28 expected IR patterns; representative prefixes are `CHECK-DAG`, `CHECK`, `CHECK-SAME`, `CHECK-NEXT`, `CHECK-NOT`, `WIN-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
