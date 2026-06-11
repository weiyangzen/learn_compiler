# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/dupq-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/dupq-diagnostics.s`
Negative test for `dupq`. It checks lane ranges per element size (`b/h/s/d`) and rejects mismatched destination/source element widths.

Integration role: parser validation for lane-broadcast-from-128-bit-quad forms. Study note: the allowed lane counts reveal the operation is tied to a fixed 128-bit source segment.
