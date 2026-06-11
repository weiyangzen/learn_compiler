# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/Mips/print-assembled-snippet.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/Mips/print-assembled-snippet.s`
Purpose: assembled-snippet hex extraction test for 32-bit and 64-bit MIPS Linux triples. Important bits: hand-written `add $2, $5, $4` and expected identical hex across both triples. Dependencies/integration: validates exegesis snippet materialization and hex serialization on MIPS. Risks/study notes: good check that pointer width does not alter this snippet’s encoding path.
