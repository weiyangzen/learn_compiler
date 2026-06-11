# Research: sources/llvm-project/llvm/test/MC/Hexagon/v67t_align.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v67t_align.s`
Arch-specific alignment/disassembly test showing how `.align 32` is padded into packets/nops on `hexagonv67t`. It depends on packet formatting in objdump and integrates as layout/output regression coverage. Risk is output-format brittleness.
