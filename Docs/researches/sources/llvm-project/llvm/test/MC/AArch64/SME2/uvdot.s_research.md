# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uvdot.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uvdot.s`
Positive encode/decode round-trip coverage for many `uvdot` variants, including `za.s` with halfword or byte inputs and `za.d` forms gated by `+sme2,+sme-i16i64`. Important configuration is the five-way harness: assembly encoding check, feature-missing error check, objdump disassembly check, unknown-instruction check when `-sme2`, and binary re-disassembly from extracted encodings. Integration role is regression coverage for the MC assembler, disassembler, and feature gating; main risk is accidental gaps despite many cases because the file is example-heavy rather than schema-driven.
