# Research: sources/rust/tests/ui/lint/must_not_suspend/allocator.rs

## Purpose
allocator.rs is a diagnostic-emitting UI test for must_not_suspend lint coverage. It exercises must_not_suspend using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: must_not_suspend
- crate attributes: #![feature(must_not_suspend, allocator_api)], #![deny(must_not_suspend)]
- item attributes: #[must_not_suspend]
- referenced APIs/types: Box, NonNull, drop, Result, async, await
- declared items: use std, use std, struct MyAllocatorWhichMustNotSuspend, impl Allocator, fn allocate, fn deallocate, plus 2 more

## Control Flow
- Source-level flow centers on async/await suspension points, looping/control-flow constructs, unsafe blocks or unsafe items, impl placement and method resolution.
- Key declarations encountered by the compiler include use std, use std, struct MyAllocatorWhichMustNotSuspend, impl Allocator, fn allocate, fn deallocate, plus 2 more.
- The first diagnostic expectation is `//~^ ERROR allocator \`MyAllocatorWhichMustNotSuspend\` held across a suspend point, but should not be`, anchoring the lint flow for this test.

## Dependencies
- imports: use std::alloc::*, use std::ptr::NonNull
- feature gates: must_not_suspend, allocator_api
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- async lowering changes can affect which temporaries are considered live across await

## Test/Build Signals
- UI directives: //@ edition: 2021
- Expected diagnostics: ERROR=1
