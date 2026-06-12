# Research: sources/rustfmt/src/rustfmt_diff.rs

## Purpose
This file computes and prints line-oriented diffs between original and formatted output, and serializes modified line chunks for machine consumption.

## Important APIs/Data Structures
`DiffLine` marks context, expected added lines, and resulting removed lines. `Mismatch` stores line numbers and diff lines. `ModifiedChunk` and `ModifiedLines` represent compact edit chunks. `OutputWriter` abstracts optional colored stdout output. Public functions include `make_diff` and `print_diff`.

## Control Flow
`make_diff` walks `diff::lines(expected, actual)`, maintains context queues and line counters, and emits `Mismatch` blocks. `ModifiedLines::from` converts mismatches into removed/added chunks. `Display` and `FromStr` serialize/parse chunk format. `print_diff` writes titles and colored +/- lines with optional verbose line terminators.

## Dependencies
It depends on the `diff` crate, terminal color support, stdout writing, `Config`, `Color`, and `Verbosity`.

## Integration Points
Rustfmt check/test modes use this to display formatting mismatches and to report modified line ranges. `configuration_snippet.rs` uses `make_diff` for documentation snippet validation.

## Risks
Line-number bookkeeping is sensitive around zero context, trailing newlines, and adjacent mismatches. `OutputWriter` unwraps terminal writes. The serialized chunk parser returns only `Err(())`, so parse failure details are unavailable.

## Test/Build Signals
Embedded tests cover simple diffs, multiple mismatches, zero context, trailing newline differences, and `ModifiedLines` parsing failures.
