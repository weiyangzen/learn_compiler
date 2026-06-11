# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbi.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbi.s`
Purpose: positive encoding, disassembly, and fixup coverage for CORE-V immediate-branch instructions.

Important symbols/configuration: tests `cv.beqimm` and `cv.bneimm` with numeric targets and label targets; labels `label1` and `label2` anchor branch disassembly and relocation/fixup checks. Uses `llvm-mc -show-encoding`, `llvm-objdump -M no-aliases`, and a no-extension rejection path.

Dependencies/integration: validates MC parsing, encoding bytes, symbolic fixup generation (`fixup_riscv_branch`), and objdump rendering for XCVbi.

Risks: the label-target checks rely on exact displayed offsets and fixup naming, so formatting changes in MC output could break the test without semantic regressions.

Study notes: the quoted-byte syntax with `'A'` markers is the usual LLVM convention for bytes participating in a relocation/fixup. This file is a compact example of that style.
