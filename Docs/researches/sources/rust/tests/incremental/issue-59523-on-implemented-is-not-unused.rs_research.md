# Research: sources/rust/tests/incremental/issue-59523-on-implemented-is-not-unused.rs

## Purpose
We should not see the unused_attributes lint fire for rustc_on_unimplemented, but with this bug we are seeing it fire (on subsequent runs) if incremental compilation is enabled. FIXME(#62277): could be check-pass?

## Important APIs/Data Structures
- `trait Index`
- `type Output`
- `fn index`
- `fn main`
- `impl Index<usize> for [i32]`

## Control Flow
- `if` appears 1 time
- `for` appears 2 times
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: bpass1 bpass2`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Strict lint levels intentionally convert unused attributes or features into failures.

## Test/Build Signals
- directive `revisions: bpass1 bpass2`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`

