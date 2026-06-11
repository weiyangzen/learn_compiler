# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sdot.s

Source group: `group-006720-9e2d1e549f6d`
Grouped report: `Docs/researches/groups/group-006720-9e2d1e549f6d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sdot.s`
- Purpose: exhaustive MC regression for SME2 `sdot` encodings/pretty-printing on AArch64, covering matrix destinations `za.s` and `za.d`.
- Important symbols/config: `RUN:` lines exercise `llvm-mc`, `llvm-objdump`, round-trip disassembly, feature rejection, and unknown decode; main check prefixes are `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, `CHECK-UNKNOWN`.
- Dependencies/coverage: requires `-mattr=+sme2,+sme-i16i64`; visible forms span `.h` and `.b` sources, scalar/vector-pair/vector-quad operands, indexed lane forms, `vgx2` and `vgx4`, shorthand forms without explicit `vgx*`, and wraparound register groups like `{z31, z0}` / `{z31 - z2}`.
- Integration role, risks, study notes: this is a broad encoder/decoder contract for assembler aliases and canonical printing; biggest risk is brittleness from huge duplicated matrices and exact formatting expectations, but it is useful as a map of accepted SME2 `sdot` spellings and which ones canonicalize to explicit `vgx2`/`vgx4`.
