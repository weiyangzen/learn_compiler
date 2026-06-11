# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecd.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecd.s`
Positive test for `uqdecd` scalar (`x0`/`w0`) and vector (`z0.d`) forms, including aliases and MOVPRFX-compatible sequences. Dependencies are the SVE/SME feature gates, encoder/decoder, and MOVPRFX compatibility logic; study the separate encodings for scalar vs vector destinations and shared pattern/immediate space.
