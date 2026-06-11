# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecw.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecw.s`
Positive test for `uqdecw` scalar and `z0.s` vector forms with aliases, full predicate-pattern space, and MOVPRFX-safe usage. The RUN lines verify assembly, encoding, round-trip disassembly, and disabled-feature `<unknown>` behavior; study notes are the width-specific opcode-field changes relative to the other `uqdec*` files.
