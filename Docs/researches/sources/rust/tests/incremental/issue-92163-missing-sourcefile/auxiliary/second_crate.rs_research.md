# Research: sources/rust/tests/incremental/issue-92163-missing-sourcefile/auxiliary/second_crate.rs

## Purpose
Note: adding `first_crate` to the extern prelude (instead of using `extern_crate`) appears to be necessary to trigger the original incremental compilation bug. I'm not entirely sure why this is the case

## Important APIs/Data Structures
- `fn make_it`

## Control Flow
- `panic` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- test directive `compile-flags:--extern first_crate`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `compile-flags:--extern first_crate`.

## Risks
- Auxiliary crate metadata loading is behavior under test, not incidental scaffolding.

## Test/Build Signals
- directive `compile-flags:--extern first_crate`

