# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umlal.s

Source group: `group-006724-b9b4b3a92af9`
Grouped report: `Docs/researches/groups/group-006724-b9b4b3a92af9_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlal.s`
- Purpose: exhaustive MC-layer encoding and disassembly test for SME2 `umlal`, covering unsigned multiply-accumulate long into `za.s`.
- Configuration: `RUN:` lines exercise assembly, object emission, disassembly, feature-gating failure, unknown-instruction fallback, and encode→disassemble round-trip. All positive paths require `-mattr=+sme2`.
- Important checks: `CHECK-INST` validates canonical printed syntax, `CHECK-ENCODING` validates exact bytes, `CHECK-ERROR` ensures the instruction is rejected without SME2, and `CHECK-UNKNOWN` ensures objdump prints `<unknown>` when SME2 decoding is disabled.
- Coverage shape: the file spans plain vector-vector forms, indexed-lane forms, `vgx2` and `vgx4` grouped operands, grouped source pairs on either side, and alias spellings such as `{z0.h - z1.h}` being canonicalized to `{ z0.h, z1.h }`.
- Dependencies/integration: depends on `llvm-mc`, `llvm-objdump`, `FileCheck`, and shell `sed`; it is an assembler/disassembler regression suite rather than semantic execution coverage.
- Risks: very table-driven and repetitive, so it is easy for future encoding changes or canonical-print tweaks to require many synchronized edits; it also validates only accepted encodings, not malformed operands.
- Study notes: the printed form normalizes list syntax and explicitly prints `vgx2`/`vgx4`; the test also documents that SME2-disabled disassembly intentionally loses mnemonic knowledge even for valid encodings.
