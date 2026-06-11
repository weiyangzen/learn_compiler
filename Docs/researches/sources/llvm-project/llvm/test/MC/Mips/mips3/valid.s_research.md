# Research: sources/llvm-project/llvm/test/MC/Mips/mips3/valid.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips3/valid.s`
Broad positive suite for MIPS3 on `mips64-unknown-linux`; it adds 64-bit integer/FP instructions (`dadd*`, `dsll*`, `ld/ldl/ldr/lwu`, `scd`, `cvt.*.l`) and checks many `D64`-suffixed `MCInst` names while still exercising aliases, fixups, and `%hi/%lo(g_8)` relocations. Important symbols are `a:`, local `1:`, and `g_8`; integration-wise this is the main “assembler, encoder, printer, fixup, and relocation” coverage for the MIPS3 mode, with brittleness from exact canonical text and raw encoding bytes.
