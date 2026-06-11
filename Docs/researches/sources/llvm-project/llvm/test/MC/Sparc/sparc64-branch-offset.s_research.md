# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc64-branch-offset.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc64-branch-offset.s`
Purpose: object/disassembly test for SPARC64/V9 branch offset bit packing. It specifically stresses forward/backward encodings for `brz/brlez/brlz/brnz/brgz/brgez` and OSA2011 `cwb*`/`cxb*` reg/reg and reg/imm branches, with comments calling out the risk that offset bits might trample condition/immediate fields; integration role is low-level encoder correctness for nonstandard branch layouts.
