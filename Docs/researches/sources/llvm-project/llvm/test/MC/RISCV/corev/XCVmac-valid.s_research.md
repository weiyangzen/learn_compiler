# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmac-valid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmac-valid.s`
Purpose: positive encoding/disassembly coverage for CORE-V multiply-accumulate instructions and their canonical printed forms.

Important symbols/configuration: uses `+xcvmac`, `-M no-aliases`, object round-trip, and no-extension rejection. Tests plain MAC/MSU, multiply-high/low signed and unsigned families, and immediate-shift variants at `0`, `16`, and `31`.

Dependencies/integration: validates opcode bytes and canonical disassembly spelling for XCVmac.

Risks: alias normalization is significant here. Several user spellings (`cv.mulhhs`, `cv.mulhhu`, `cv.muls`, `cv.mulu`) are expected to disassemble as `cv.*n ..., 0`, so backend mnemonic aliasing is part of the tested contract.

Study notes: this file is a strong reference for how the extension collapses “base” multiply operations into the same encodings as the zero-immediate `...n` forms.
