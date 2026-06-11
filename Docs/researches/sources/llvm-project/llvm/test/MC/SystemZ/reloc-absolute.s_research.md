# Research: sources/llvm-project/llvm/test/MC/SystemZ/reloc-absolute.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/reloc-absolute.s`
Covers absolute fixup lowering for many SystemZ addressing forms and `.insn` encodings, checking both `--show-encoding` fixup kinds (`FK_390_U12Imm`, `FK_390_S20Imm`) and final object/disassembly lowering. Key symbols are local objects `a`, `b`, `c` and symbol differences like `b-a`; role is validating assembler-side relocation splitting across BD12/BD20/BDX12/BDX20/SS*/vector formats. Risk/study note: because offsets are symbol differences within one file, this primarily tests fixup selection/placement rather than linker behavior.
