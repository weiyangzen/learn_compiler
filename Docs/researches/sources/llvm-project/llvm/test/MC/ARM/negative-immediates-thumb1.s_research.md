# Research: sources/llvm-project/llvm/test/MC/ARM/negative-immediates-thumb1.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/negative-immediates-thumb1.s`
Purpose: positive Thumb1 regression for the `NegativeImmediates` feature, proving that wrapped constants like `0xFFFFFFF9` are canonicalized into opposite-sign `adds/subs` encodings on Cortex-M0. Dependencies/integration: the second RUN line with `-mattr=+no-neg-immediates` verifies the transform is feature-controlled, so the main study note is that this is assembler canonicalization behavior, not a separate ISA encoding.
