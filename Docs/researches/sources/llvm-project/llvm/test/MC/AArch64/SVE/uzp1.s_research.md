# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uzp1.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uzp1.s`
Positive test for `uzp1` across all data widths and predicate widths. Dependencies are overloaded instruction selection plus encoder/decoder support for both z- and p-register forms; study the separate encodings for data vs predicate unzip.
