# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sclamp.s

Source group: `group-006719-6f8b15de8ebf`
Grouped report: `Docs/researches/groups/group-006719-6f8b15de8ebf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sclamp.s`
- Purpose: positive MC test for SME2 `sclamp`, checking encodings for signed clamp across `.b/.h/.s/.d` and both 2-vector and 4-vector destination-list forms.
- Important symbols/configuration: standard encode/disassemble/object/unknown/round-trip `RUN` stack; each instruction includes expected bytes and normalized disassembly text.
- Dependencies: SME2 instruction definitions for `sclamp`, vector-list operand classes, element-width-specific encodings, and disassembler formatting of list syntax.
- Integration role: validates that the assembler accepts all supported destination list widths and element sizes, and that the disassembler reconstructs canonical list formatting.
- Risks: only representative register combinations are sampled; boundary behavior like invalid lane counts or aliasing is deferred to diagnostics. Because `.b/.h/.s/.d` are all present, backend bitfield mistakes by width are likely to be caught.
- Study notes: the file is structured by element width first, then list size. Comparing the 2-vector and 4-vector groups is a good way to identify the extra list-size control bit(s) in the encoding.
