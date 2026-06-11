# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsll.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsll.s`
Exhaustive MC encoding/decoding test for `umlsll` in SME2, covering many operand shapes: direct Z operands, indexed lanes, ZA `s` and `d` tiles, and `vgx2`/`vgx4` grouped vector-list forms. Important configuration is `-mattr=+sme2,+sme-i16i64`; the extra `sme-i16i64` gate matters here and distinguishes this file from simpler SME2-only tests. It depends on `llvm-mc`, `llvm-objdump`, `sed`, and `FileCheck`, and its role is to lock assembler spelling, exact encodings, round-trip disassembly, and `<unknown>` fallback when SME2 is disabled. Main risk is brittleness from the very large enumerated matrix: aliases like `{z0.b-z1.b}` vs explicit lists and wraparound lists such as `{z31.b, z0.b}` must stay synchronized with parser/printer behavior.
