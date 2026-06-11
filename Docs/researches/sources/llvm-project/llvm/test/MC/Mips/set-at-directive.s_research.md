# Research: sources/llvm-project/llvm/test/MC/Mips/set-at-directive.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-at-directive.s`
Exhaustive positive test that `.set at=$reg` remaps macro-expansion scratch register selection for a large-offset `lw`. Each block checks that the synthesized `lui/addu/lw` sequence uses the configured AT register, including aliases like `$a0`, `$gp`, `$sp`, `$ra`; integration-wise this protects macro expander dependence on assembler environment state.
