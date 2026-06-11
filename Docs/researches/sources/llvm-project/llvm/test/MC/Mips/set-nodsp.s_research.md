# Research: sources/llvm-project/llvm/test/MC/Mips/set-nodsp.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-nodsp.s`
Checks runtime feature toggling of DSP ASEs with `.set nodsp`, `.set dsp`, and `.set dspr2`. Representative instructions are `lbux` and `append`; the key risk is incorrect interaction between command-line `+dspr2` and local directive-based enable/disable state.
