# Research: sources/rust/src/tools/miri/tests/pass/intptrcast.rs

## Purpose
This file is a self-contained Miri pass test focused on pointer-integer casts and permissive provenance. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: This strips provenance Some casting-to-int with arithmetic. / Test usize->ptr cast for dangling and OOB address.

## Important APIs/Data Structures
- Public or local functions exercised: `transmute_ptr_to_int`, `cast`, `cast_dangling`, `format`, `transmute`, `ptr_bitops1`, `ptr_bitops2`, `ptr_eq_dangling`, `ptr_eq_out_of_bounds`, `ptr_eq_out_of_bounds_null`, plus 12 more.
- Local data structures: structs none; enums none; traits none.
- Imported APIs: `use std::mem`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `Box`, `transmute`, `ptr::`, `alloc`.

## Control Flow
`main` drives the test by invoking or constructing `cast`, `cast_dangling`, `transmute`, `ptr_bitops1`, `ptr_bitops2`, `ptr_eq_dangling`, `ptr_eq_out_of_bounds`, `ptr_eq_out_of_bounds_null`, `ptr_eq_integer`, `zst_deref_of_dangling`, plus 2 more. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 22 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares compile flags `//@compile-flags: -Zmiri-permissive-provenance`.
Runtime dependencies are standard allocation, collection, or allocator interfaces; raw pointer, metadata, and provenance operations. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
