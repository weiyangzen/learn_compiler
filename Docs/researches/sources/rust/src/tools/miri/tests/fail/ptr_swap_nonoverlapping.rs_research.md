# Research: sources/rust/src/tools/miri/tests/fail/ptr_swap_nonoverlapping.rs

## Purpose
This failing test exercises a focused Miri regression case. Source comments describe: This is a regression test for <https://github.com/rust-lang/miri/issues/4188>: The precondition; check in `ptr::swap_nonoverlapping` was incorrectly disabled in Miri.. The file is a failing regression case named `ptr-swap-nonoverlapping`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include unsafe, abort, and ptr.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`, `abort`, and `ptr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `std::ptr::addr_of_mut`, and `std::ptr::swap_nonoverlapping`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `abort`, and `ptr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
