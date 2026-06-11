# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullb.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullb.s`
Positive regression for `smullb` encodings in normal and indexed forms. `CHECK-INST`/`CHECK-ENCODING`/`CHECK-UNKNOWN` bind the instruction across assembly and disassembly paths; study note is that this file is the non-accumulating widening baseline that related `sqdm*` files build on.
