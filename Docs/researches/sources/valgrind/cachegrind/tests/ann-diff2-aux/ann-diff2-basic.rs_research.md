# Research: sources/valgrind/cachegrind/tests/ann-diff2-aux/ann-diff2-basic.rs

## Purpose
This Rust-named file is a plain text source fixture for Cachegrind annotation diff tests. Its ordered ten-line content gives stable line anchors for `cg_annotate` diff output.

## Important APIs/Data Structures
There are no Rust APIs or data structures. The meaningful structure is the sequence of source lines: `one` through `ten`.

## Control Flow
There is no executable control flow. Test control flow comes from `.vgtest` files that feed `.cgout` files and this source fixture into annotation/diff tooling.

## Dependencies
The file is distributed by `cachegrind/tests/Makefile.am` beside `ann-diff2a.cgout` and `ann-diff2b.cgout`.

## Integration Points
It integrates with `ann-diff2` expected output by giving the annotator a deterministic source path and line count.

## Risks
Changing any line text or count can shift diff annotations and invalidate expected `.post.exp` output. The `.rs` suffix may imply Rust code, but the file is intentionally just fixture text.

## Test/Build Signals
No compilation signal applies. Passing `ann-diff2` tests show that source lookup and diff annotation still match this file.
