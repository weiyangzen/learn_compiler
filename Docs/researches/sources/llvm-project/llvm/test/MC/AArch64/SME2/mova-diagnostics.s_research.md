# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/mova-diagnostics.s

Source group: `group-006719-6f8b15de8ebf`
Grouped report: `Docs/researches/groups/group-006719-6f8b15de8ebf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/mova-diagnostics.s`
- Purpose: negative assembler test for SME2 `mova`/`mov` tile-vector transfer syntax, focused on parser and operand-validation diagnostics rather than encoding.
- Important symbols/configuration: single `RUN` line uses `not llvm-mc -triple=aarch64 -show-encoding -mattr=+sme2` and `FileCheck`; `CHECK`, `CHECK-NEXT`, and `CHECK-NOT` assert exact error text and ensure only one diagnostic per bad line.
- Dependencies: LLVM MC AArch64 SME2 parser/diagnostic paths, especially validation of SVE vector lists, ZA tile slice syntax (`za*h`, `za*v`, bare `za.d[...]`), element suffix matching, index-range forms like `0:1`, and rejection of `vgx2`/`vgx4` where not allowed.
- Integration role: complements `mova.s` by pinning failure behavior for malformed multi-vector sequences, bad select offsets, mismatched suffixes, inconsistent operand directions, and illegal VG suffix usage.
- Risks/study notes: diagnostics are string-fragile, so wording changes in the backend will break tests; useful study anchors are the operand classes implied here: consecutive vector-list size/alignment rules, ZA slice kind/suffix agreement, and the special-case rule that tile-to-vector/vector-to-tile forms reject explicit VG suffixes.
