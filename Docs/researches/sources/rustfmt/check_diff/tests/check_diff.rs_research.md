# Research: sources/rustfmt/check_diff/tests/check_diff.rs

## Purpose
Exercises core `check_diff` behavior without invoking real rustfmt binaries by using simple fake `CodeFormatter` implementations.

## Important APIs/data structures
Defines `DoNothingFormatter` and `AddWhiteSpaceFormatter`, both implementing `CodeFormatter`. Uses `CheckDiffRunners`, `Repository`, `RustFmtFileFinder`, and `check_diff`.

## Control flow
The file discovery tests create non-nested and nested `.rs` files and count iterator results. The diff tests run one worker over a temp repository and assert that equal formatters produce zero errors while differing formatters produce at least one error.

## Dependencies
Depends on `check_diff`, `std::fs::File`, and `tempfile::Builder`. It avoids git, cargo, and rustfmt by using fake formatters.

## Integration points
Validates the library's producer/consumer diff loop and file finder API. It also checks `Repository::new` and path-backed tempdir ownership.

## Risks
The fake formatters are much simpler than `RustfmtRunner`, so process execution failures, stderr handling, config flags, and ignored rustfmt files are not covered. Relative tempdir creation can be sensitive to current directory changes from other tests.

## Test/build signals
Passing tests indicate file traversal and diff aggregation work for basic repositories. They do not prove the end-to-end rustfmt build-and-compare workflow.
