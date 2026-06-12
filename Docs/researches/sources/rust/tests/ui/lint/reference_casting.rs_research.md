# Research: sources/rust/tests/ui/lint/reference_casting.rs

## Purpose
reference_casting.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises reference_casting using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- item attributes: #[repr(align(16))], #[repr(C)], #[repr(C)], #[repr(transparent)]
- referenced APIs/types: Box, UnsafeCell, transmute, extern
- declared items: fn ffi, fn int_ffi, fn static_u8, fn ref_to_mut, static NUM, fn generic_ref_cast_mut, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, unsafe blocks or unsafe items, FFI declarations, constant/static item handling.
- Key declarations encountered by the compiler include fn ffi, fn int_ffi, fn static_u8, fn ref_to_mut, static NUM, fn generic_ref_cast_mut, plus 2 more.
- The first diagnostic expectation is `//~^ ERROR casting \`&T\` to \`&mut T\` is undefined behavior`, anchoring the lint flow for this test.

## Dependencies
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ check-fail
- Expected diagnostics: ERROR=57
