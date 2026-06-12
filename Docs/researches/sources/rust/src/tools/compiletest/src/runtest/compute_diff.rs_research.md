# Research: sources/rust/src/tools/compiletest/src/runtest/compute_diff.rs

## Purpose
This file provides small diff-formatting utilities used by compiletest failure reports. It converts expected/actual strings into mismatch hunks with context and can also report multiset line differences for nondeterministic-order output.

## Important APIs/Data Structures
- `DiffLine` classifies a line as context, expected-only, or resulting-only.
- `Mismatch` stores a starting line number and the diff lines for one hunk.
- `make_diff(expected, actual, context_size)` returns structured mismatch hunks.
- `write_diff` renders hunks in compiletest's simple line-numbered format.
- `diff_by_lines` reports expected-only and actual-only line counts when order is intentionally ignored.

## Control Flow
`make_diff` walks `diff::lines`, maintains a bounded context queue before mismatches, appends trailing context after mismatches, and starts a new hunk when enough matching lines separate changes. `write_diff` renders those hunks. `diff_by_lines` counts both inputs with hash maps, computes positive count differences, sorts lines for deterministic output, and prints two sections.

## Dependencies
The file depends on `std::collections::VecDeque`, `HashMap`, `std::fmt::Write`, and the external `diff` crate.

## Integration Points
`runtest.rs`, `pretty.rs`, and `mir_opt.rs` call these helpers when source, expected-output, or MIR snapshots differ. `runtest.rs` also uses structured `DiffLine` data to show when normalization changed mismatched output.

## Risks
- The hunk algorithm removes an initial sentinel result, so off-by-one errors in queue handling would affect all diff displays.
- `diff_by_lines` intentionally ignores ordering, which is appropriate only when the caller has opted into unordered comparison.
- The renderer is simple and does not include file names or unified-diff headers.

## Test/Build Signals
There are no direct tests in this file, but it is exercised whenever compiletest expected output differs. A useful signal is readable line-numbered diff output during UI, pretty, rustdoc, and MIR snapshot failures.
