# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-avx512dq.s

Source group: `group-007152-d5e4773f866e`
Grouped report: `Docs/researches/groups/group-007152-d5e4773f866e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-avx512dq.s`
- Purpose: broad `llvm-mca` resource-model test for full-width AVX-512DQ on Skylake Server, mixing opmask ALU/move ops with ZMM vector logicals, broadcasts, conversions, extracts/inserts, FP classification, range/reduce, mask moves, and `vpmullq`.
- Key configuration: same fixed `RUN:` setup for `skylake-avx512`; `CHECK` tables assert instruction metrics and SKX port pressure. The resource map explicitly names `SKXPort0`..`SKXPort7`, `SKXDivider`, and `SKXFPDivider`.
- Important symbols/instruction families:
  - Opmask ops: `kadd*`, `kand*`, `kmovb`, `knotb`, `korb`, `kortestb`, `kshift*`, `ktest*`, `kxor*`.
  - ZMM logical/broadcast ops: `vand*`, `vor*`, `vxor*`, `vbroadcast*`.
  - Conversion pipeline: `vcvt*qq*`, `vcvtt*`, `vcvtu*`, with masked, zeroing, and broadcast-memory forms.
  - Lane moves and classification: `vextract*`, `vinsert*`, `vfpclass*`.
  - Arithmetic/special FP ops: `vpmullq`, `vrange*`, `vreduce*`.
- Dependencies and integration role: this file relies on `llvm-mca` instruction-table output, the SKX scheduler descriptions for AVX-512DQ, and X86 EVEX syntax handling including `{sae}`, broadcast loads, and mask forms. It acts as a dense regression surface for many unrelated DQ opclasses in one place.
- Notable modeled behavior visible here: simple logical ZMM ops are cheap and symmetric; memory forms predictably add load pressure; `kmovb` store/load cases exercise both `MayLoad` and `MayStore`; conversion and reduce/range instructions have materially different costs from pure logical ops; `vpmullq` is among the heavier integer vector ops here; `{sae}` variants usually preserve the same scheduling numbers as non-`{sae}` register forms.
- Risks/study notes: this file is especially brittle because it couples many instruction families to exact numeric expectations. It is useful for comparing how SKX models register-only vs broadcast-memory vs masked variants, and for seeing that some mnemonic spellings in checks normalize immediate values (`$0xab` printed as `$171`) and specialized aliases (`vfpclasspdz`, etc.), which can matter if output formatting changes.
