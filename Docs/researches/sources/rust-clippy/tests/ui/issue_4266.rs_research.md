# Research: sources/rust-clippy/tests/ui/issue_4266.rs

## Purpose
This regression test preserves behavior for the historical issue_4266 scenario encoded in the source. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Functions: sink1, sink1_elided, one_to_one, one_to_one_elided, all_to_one, new, print, main
- Structs: Foo
- Impl blocks: Foo
- API families used: format!/println!/write! family, numeric casts/arithmetic, synchronization/futures

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Async functions create futures whose captures and yield points are analyzed at compile time.

## Dependencies
- Crate attributes: #![allow(dead_code)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.

## Risks
- Async desugaring can move captured values across yield points, making Send-ness and lifetime diagnostics sensitive.

## Test/Build Signals
- Source size: 44 lines, 671 bytes.
- Lint levels are declared with crate attributes, including #![allow(dead_code)].
- Inline comments mark expected behavior, including: lint; ok; async fn unrelated(_: &str, _: &str) {} // Not allowed in async fn.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
