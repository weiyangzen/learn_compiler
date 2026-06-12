# Research: sources/rust/tests/incremental/issue-39828/auxiliary/generic.rs

## Purpose
Auxiliary crate or module used by a paired incremental regression test for `issue-39828`.

## Important APIs/Data Structures
- `fn foo`

## Control Flow
- `cfg` appears 1 time
- `rustc_partition_reused` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions:rpass1 rpass2`; `compile-flags: -Z query-dep-graph`.

## Risks
- Reuse assertions are coupled to rustc query or codegen partition names.

## Test/Build Signals
- directive `revisions:rpass1 rpass2`
- directive `compile-flags: -Z query-dep-graph`
- feature gates: `rustc_attrs`
- uses rustc codegen partition reuse/codegen assertions

