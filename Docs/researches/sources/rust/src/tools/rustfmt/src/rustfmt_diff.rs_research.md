# Research: sources/rust/src/tools/rustfmt/src/rustfmt_diff.rs

## Purpose
This file computes and prints line-based diffs between expected and actual formatting output, and serializes modified line chunks.

## Important APIs/data structures
`DiffLine` classifies context, expected, and resulting lines. `Mismatch` stores a changed hunk with formatted and original line numbers. `ModifiedChunk` and `ModifiedLines` represent compact file edits. `OutputWriter` abstracts optional colorized stdout.

## Control flow
`make_diff` walks `diff::lines`, tracks line numbers and a context queue, starts new mismatches when context gaps exceed the requested size, and emits hunks. `ModifiedLines` converts mismatches to patch-like chunks. `print_diff` renders colored `+` and `-` lines with optional verbose line terminators.

## Dependencies
It depends on the `diff` crate, terminal color support, and config color/verbosity options.

## Integration points
Rustfmt check mode, tests, and documentation snippet validation use this to report mismatches and serialize changed ranges.

## Risks
Line-number accounting and context hunk splitting are easy to regress. The names `Expected` and `Resulting` reflect rustfmt's comparison perspective and must be interpreted consistently by conversion code.

## Test/build signals
The embedded tests cover simple and multiple diffs and modified-line serialization. Additional signals include check-mode output, verbose output, and color settings.
