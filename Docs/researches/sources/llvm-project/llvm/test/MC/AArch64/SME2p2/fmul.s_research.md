# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmul.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmul.s`
- Purpose: positive encode/decode coverage for SME2.2 multi-vector `fmul`.
- Key symbols/config: systematically covers 16/32/64-bit elements, 2-register and 4-register group sizes, and scalar-third vs vector-list-third forms; checks exact bytes and unknown-disassembly without `sme2p2`.
- Integration role: broad functional smoke test for one of the new SME2.2 arithmetic forms.
- Risks/study notes: because it is matrix-like and exhaustive, this file is a strong reference for encoded field positions tied to element width and vector-count mode.
