# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smlall.s

Source group: `group-006721-0c628cba9c2e`
Grouped report: `Docs/researches/groups/group-006721-0c628cba9c2e_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlall.s`
- Purpose: exhaustive MC regression for `smlall` encodings, disassembly, feature gating, and round-trip re-disassembly.
- Key configuration: every RUN line uses `llvm-mc`/`llvm-objdump` with `-triple=aarch64`; this instruction set is gated by `+sme2,+sme-i16i64`, and negative checks verify rejection without SME2 plus `<unknown>` disassembly when objdump lacks SME2.
- Coverage: direct register forms, indexed-lane forms, `za.s` from `.b` sources, `za.d` from `.h` sources, `vgx2` and `vgx4` vector-list forms, list-vs-range syntax aliases, and list-to-list forms. `CHECK-INST` also documents canonical pretty-printing of brace lists and implied `vgx` forms.
- Dependencies/integration: depends on LLVM MC parser, AArch64 SME2 encoder/decoder, `FileCheck`, `sed`, and objdump feature dispatch. This is a high-volume opcode-table regression for the assembler/disassembler surface.
- Risks/study notes: the file is highly repetitive and likely table-generated or hand-expanded; maintenance risk is copy/paste drift. It is strong on valid-form breadth but contains no operand-diagnostic coverage.
