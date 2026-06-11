# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ustmopa-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ustmopa-diagnostics.s`
Negative diagnostics for `ustmopa` under `+sme-tmop`, covering invalid ZA rows, malformed 2-register lists, restricted `z20..z23`/`z28..z31` lane-source registers, lane range `[0,3]`, and illegal suffixes. This file is useful study material because the `CHECK` strings spell out the tmop-specific register-class rules more clearly than the positive file.
