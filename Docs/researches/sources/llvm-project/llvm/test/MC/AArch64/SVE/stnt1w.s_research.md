# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1w.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1w.s`
Positive `stnt1w` encoding/disassembly coverage, with bare/list aliases, VL-scaled immediates, and register-offset `lsl #2`. It serves as the width-`w` non-temporal store regression and confirms disabled-SVE decode falls back to `<unknown>`.
