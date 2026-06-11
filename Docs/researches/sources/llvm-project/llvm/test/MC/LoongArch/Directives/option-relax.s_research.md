# Research: sources/llvm-project/llvm/test/MC/LoongArch/Directives/option-relax.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Directives/option-relax.s`
Simpler relax/norelax directive test without stack nesting. It verifies that `.option relax` adds `R_LARCH_RELAX` alongside `PCALA_*` relocations for `la.pcrel`, while `.option norelax` suppresses them; integration role is direct relocation-policy coverage. Risk is low.
