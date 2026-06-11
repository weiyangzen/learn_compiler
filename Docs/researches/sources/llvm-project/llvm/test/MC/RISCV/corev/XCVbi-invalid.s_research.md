# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbi-invalid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbi-invalid.s`
Purpose: negative tests for CORE-V immediate branching (`+xcvbi`).

Important symbols/configuration: covers `cv.beqimm` and `cv.bneimm`; checks invalid register operands, comparison-immediate range `[-16, 15]`, and branch-target immediate alignment/range constraints requiring 2-byte multiples in `[-4096, 4094]`.

Dependencies/integration: assembler diagnostics only, using `FileCheck` on stderr.

Risks: only immediate-form diagnostics are covered here; symbolic branch targets are handled in the positive file. If fixup kinds or symbolic parsing change, this file will not catch that.

Study notes: the file makes the operand model explicit: `(reg, small signed compare-immediate, branch displacement)`.
