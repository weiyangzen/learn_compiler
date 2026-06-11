# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z15.s

Source group: `group-006947-617b5fb75a6b`
Grouped report: `Docs/researches/groups/group-006947-617b5fb75a6b_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z15.s`
- Purpose: positive encoding coverage for z15/`arch13` additions. The file checks both new instructions and many new aliases introduced on top of existing vector/storage encodings.
- Important configuration: `llvm-mc -mcpu=z15` and `-mcpu=arch13`; exact byte checks for register-register, displacement, mask/immediate, and optional-operand forms. Several cases intentionally assemble one mnemonic and expect another in `CHECK`, proving alias normalization.
- Important symbols/instruction groups: new scalar ops `dfltcc`, `kdsa`, `mvcrl`, `popcnt`, `sortl`; logical 3-register families `ncgrk`, `ncrk`, `nngrk`, `nnrk`, `nogrk`/`notgr`, `nork`/`notr`, `nxgrk`, `nxrk`, `ocgrk`, `ocrk`; conditional select families `selgr*`, `selfhr*`, `selr*` where suffix aliases map to fixed condition-code immediates; vector byte-reverse load/store and replicate families `vlbr*`, `vlbrrep*`, `vlebr*`, `vler*`, `vstbr*`, `vstebr*`, `vster*`; conversion families `vcefb`, `vcelfb`, `vcfeb`, `vcfpl`, `vcfps`, `vclfeb`, `vclfp`, `vcsfp` and `w*` scalar aliases.
- Dependencies: SystemZ MC alias resolution is central here. Examples like `ldrv` checked as `vllebrzg`, `lerv` checked as `vllebrze`, and `stdrv`/`sterv` checked as vector-store mnemonics show dependence on canonical mnemonic selection in LLVM’s asm printer.
- Integration role: this file is both a feature gate for z15 instructions and a compatibility test for front-end assembly syntax accepted by the MC layer. It protects binary tooling against regressions in alias handling, condition suffix decoding, and vector element-index encoding.
- Risks: alias-heavy tests can fail on harmless pretty-print changes; the same encoding is often tested through multiple synonymous spellings, which increases maintenance load. As with the z14 file, negative coverage is absent, so parser rejection and feature-gating failures are tested elsewhere if at all.
- Study notes: read this file as two layers: true new opcodes, and new user-facing assembly spellings that canonicalize to older/internal mnemonics. The `sel*` blocks are particularly good references for how condition suffixes compile into 4-bit mask fields.
