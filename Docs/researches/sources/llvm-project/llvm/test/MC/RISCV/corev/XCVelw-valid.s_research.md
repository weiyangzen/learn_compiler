# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVelw-valid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVelw-valid.s`
Purpose: positive encoding/disassembly tests for direct `cv.elw` instruction forms.

Important symbols/configuration: uses `+xcvelw`; covers positive, small, and negative immediates (`1024`, `1`, `-1024`) and checks exact encoding bytes plus no-extension rejection.

Dependencies/integration: standard assembler, object, and objdump round-trip.

Risks: only integer-offset addressing is covered here; symbol-based lowering is separated into the pseudo test. Whitespace in one expected disassembly line (`cv.elw  a2`) is slightly inconsistent and may be formatter-sensitive.

Study notes: together with the pseudo file, this gives both raw instruction and convenience syntax coverage for the extension.
