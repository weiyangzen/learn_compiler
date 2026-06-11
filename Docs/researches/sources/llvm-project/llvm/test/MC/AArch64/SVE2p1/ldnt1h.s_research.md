# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1h.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1h.s`
Purpose: positive encoding/disassembly test for `ldnt1h` with 2-vector and 4-vector forms. Symbols/config: `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, `CHECK-UNKNOWN`; features accepted under `+sme2` or `+sve2p1`, rejected otherwise; covers register-offset, base-only, and `mul vl` addressing with `lsl #1`. Deps/integration: drives `llvm-mc`, `llvm-objdump`, `sed`, `FileCheck` to verify encode, decode, and round-trip stability. Risks/study: encodings differ by list width and addressing mode bits, so decoder aliasing/regression is the main concern.
