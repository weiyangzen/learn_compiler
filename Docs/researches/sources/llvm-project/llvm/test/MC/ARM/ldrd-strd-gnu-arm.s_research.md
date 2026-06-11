# Research: sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-arm.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-arm.s`
Purpose: positive ARM-mode coverage for GNU `ldrd/strd` aliases that infer the second register. Important symbols are writeback, post-indexed, and offset forms using base `r10` and implicit pair `r0,r1`. Integration role is alias lowering to canonical ARM encodings; study note: it explicitly asserts no unexpected `.code 16` leakage.
