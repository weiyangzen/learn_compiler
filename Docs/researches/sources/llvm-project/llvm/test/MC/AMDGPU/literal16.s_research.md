# Research: sources/llvm-project/llvm/test/MC/AMDGPU/literal16.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/literal16.s`
Positive encoding test for `f16` literals on VI (`tonga`). It maps many textual forms to inline constants or literal encodings: decimal ints, floats, raw 16-bit hex patterns, special inline values (`0`, `1`, `0.5`, `1/(2*pi)`), and K-constant forms in `v_madmk_f16`; it also shows when operand ordering forces E64 encoding. Important symbols are the `VI` prefix and the distinction between inline constant encodings versus explicit literal payloads. Risk: normalization rules are subtle, so this file is dense but valuable as a reference for canonicalization behavior.
