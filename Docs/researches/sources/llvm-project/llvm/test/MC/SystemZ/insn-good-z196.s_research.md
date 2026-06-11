# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z196.s

Source group: `group-006948-c63df0f85ff4`
Grouped report: `Docs/researches/groups/group-006948-c63df0f85ff4_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z196.s`
This file is the positive encoding suite for z196-era instructions, accepted for both `-mcpu=z196` and `-mcpu=arch9`. It checks that the assembler enables the correct instruction set level and emits stable encodings for scalar integer, floating-point conversion, crypto, branch/fixup, and atomic/conditional-memory forms.

Its two `RUN` lines are the important configuration: both CPU names must accept the same instruction inventory. Major symbol groups are three-operand register forms ending in `k` (`agrk`, `ark`, `ngrk`, `ork`, `xrk`, `sgrk`, `slrk`, etc.), halfword-immediate forms (`aghik`, `ahik`, `alhsik`, `alghsik`), large immediate forms (`aih`, `alsih`, `alsihn`, `cih`, `clih`), floating-point convert/round families (`cdfbra`, `cdgtra`, `cxftr`, `fixbra`, `ledbra`, `lexbra`, etc.), branch/fixup forms (`brcth`, `jcth` with `FK_390_PC32DBL`), crypto/system instructions (`kmctr`, `kmf`, `kmo`, `pcc`, `pckmo`), population count and bit-field ops (`popcnt`, `risbhg`, `risblg`, `rrbm`), and many load/store/conditional-memory instructions (`la*`, `loc*`, `stoc*`, `lpd*`, `slak`, `sllk`, `srak`, `srlk`).

Dependencies are again the SystemZ MC parser/encoder plus fixup handling for relocatable branches and symbol operands like `foo`, `bar+100`, and `@PLT`. Integration-wise, this file is a regression fence for several backend subsystems at once: instruction selection tables, alias/condition-code mnemonics, relocation kinds, and operand-range validation.

Risks come from density and aliasing. Many mnemonic families share one base encoding with different condition-code spellings (`loc*`, `locg*`, `locr*`, `locgr*`), so silent alias breakage is plausible. Symbolic fixups are only spot-checked for displayed kind/offset, not linked end-to-end. Study note: this file is a strong reference for z196 encoding patterns, especially how SystemZ packs condition codes, register triplets, and displacement/immediate fields across RRF/RIE/RXY-style formats.
