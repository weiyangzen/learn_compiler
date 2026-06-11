# Research: sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-aliases-invalid-wrong-error.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-aliases-invalid-wrong-error.s`
- Purpose/coverage: wrong-error baseline for malformed high-level MT aliases like `mftc0`, `mftgpr`, `mftlo`, `mfthi`, `mftacx`, `mftdsp`, `mftc1`, `mfthc1`, and `cftc1` when given memory-like operands.
- Notes: This file isolates alias-parser diagnostics from the raw `mftr/mttr` mnemonics. It matters because aliases can fail in different parser stages than the base instruction.
