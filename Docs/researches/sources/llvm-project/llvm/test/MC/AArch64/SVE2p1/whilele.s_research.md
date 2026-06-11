# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilele.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilele.s`
Positive encoding/disassembly test for `whilele` gated by `+sme2` or `+sve2p1`. It mirrors the `whilehs` structure but for the `le` relation, validating PN vs `{pN,pN+1}` spellings, element-size encodings, `vlx2`/`vlx4`, and feature-disabled `<unknown>` behavior; study it beside the diagnostics file to separate syntax rules from opcode coverage.
