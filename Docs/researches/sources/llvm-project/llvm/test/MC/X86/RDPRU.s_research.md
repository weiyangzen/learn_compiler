# Research: sources/llvm-project/llvm/test/MC/X86/RDPRU.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/RDPRU.s`
- Purpose: combined encoding and disassembly test for `rdpru` in both 32-bit and 64-bit modes.
- Important symbols/configuration: multiple `RUN` lines check both `--show-encoding` and round-trip object disassembly via `llvm-objdump`; the shared expected opcode is `0f 01 fd`.
- Integration role and study notes: stronger than the simple encoding-only tests because it validates both assembler emission and disassembler recognition. Good template for instructions where round-trip correctness matters.
