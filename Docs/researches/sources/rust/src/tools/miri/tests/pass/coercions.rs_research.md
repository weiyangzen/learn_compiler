# Research: sources/rust/src/tools/miri/tests/pass/coercions.rs

## Purpose
This file is a self-contained Miri pass test focused on coercions across references, raw pointers, closures, and unsized values. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: cannot use `square as *const ()` because we can't know whether the compiler duplicates functions, so two function pointers are only equal if they result from the same function to function pointer cast

## Important APIs/Data Structures
- Public or local functions exercised: `identity_coercion`, `fn_coercions`, `simple_array_coercion`, `square`, `coerce_ptr_wrapper`, `coerce_triv_ptr_wrapper`, `coerce_fat_ptr_wrapper`, `coerce_ptr_wrapper_poly`.
- Local data structures: structs `PtrWrapper`, `TrivPtrWrapper`; enums none; traits none.
- Imported APIs: `use std::marker::Unsize`, `use std::ops::CoerceUnsized`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`.

## Control Flow
`main` drives the test by invoking or constructing `fn`, `let`, `fn_coercions`, `const`, `g`, `identity_coercion`, `simple_array_coercion`, `coerce_ptr_wrapper`, `PtrWrapper`, `coerce_triv_ptr_wrapper`, plus 4 more. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 8 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares other directives `#![feature(coerce_unsized, unsize)]`; `#[derive(PartialEq, Eq)]`.
Runtime dependencies are only the Rust standard library and the Miri compiletest harness. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
