# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-fdot.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-fdot.s`
Purpose: full encode/decode/feature-gating test for `fdot`, including direct forms and indexed-lane forms. Important configuration is extensive: `+f16f32dot` for assembly, absence of the feature for `CHECK-ERROR`, objdump with and without the feature for known-vs-unknown disassembly, and a re-disassembly round-trip via `sed` and `llvm-mc -disassemble`. Integration role is stronger than a pure assembler test because it couples MC encoding, objdump decoding, feature predicates, and re-encoding stability; risk is combinatorial incompleteness despite many register variations. Study note: `CHECK-UNKNOWN` cases are valuable for seeing how unsupported opcodes degrade to raw words.
