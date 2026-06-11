# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmlsl-diagnostics.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmlsl-diagnostics.s`
This file is negative coverage for `fmlsl`, focused on parser and semantic validation rather than encoding. It locks down exact diagnostics for malformed vector lists, bad restricted source registers (`z0.h..z15.h`), invalid `w8..w11` tile selectors, malformed `immf:imml` slice ranges, wrong matrix suffixes, and lane bounds. Its integration role is to prevent silent relaxation in the assembler grammar; the main brittleness is that even wording changes in diagnostics will fail the test.
