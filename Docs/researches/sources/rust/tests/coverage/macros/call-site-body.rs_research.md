# Research: sources/rust/tests/coverage/macros/call-site-body.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 54 lines and lives in `sources/rust/tests/coverage/macros`.
- Detected 1 compiletest directive lines.
- Extracted 6 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `fn_with_call_site_body`: function declared as `fn fn_with_call_site_body () $body } } with_call_site_body!( // (force line break)`.
- `fn_with_call_site_inner`: function declared as `fn fn_with_call_site_inner ()`.
- `main`: function declared as `fn main()`.
- `say`: function declared as `fn say(message: &str)`.
- `with_call_site_body`: local macro used to shape repeated test code or spans.
- `with_call_site_inner`: local macro used to shape repeated test code or spans.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.

## Dependencies
- No explicit imports, auxiliary crates, or compile flags were detected in this file.

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ edition: 2024.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ edition: 2024.
