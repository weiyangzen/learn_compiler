# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1w.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1w.s`
Purpose: positive encoding/disassembly coverage for `ldnt1w`, mirroring the `ldnt1h` structure but for `.s` elements and `lsl #2` register-offset scaling. Dependencies are the standard SVE MC test pipeline plus feature-disable unknown-disassembly checks. Study note: compare its opcode bytes and scale factor to `ldnt1h.s` to see the element-width-driven encoding deltas.
