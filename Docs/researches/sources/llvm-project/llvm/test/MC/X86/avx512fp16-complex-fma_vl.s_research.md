# Research: sources/llvm-project/llvm/test/MC/X86/avx512fp16-complex-fma_vl.s

Source group: `group-006978-d6541a5883ae`
Grouped report: `Docs/researches/groups/group-006978-d6541a5883ae_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512fp16-complex-fma_vl.s`
- Purpose: VL companion to the previous file, covering aliasing warnings for complex-FMA instructions on `ymm` and `xmm` vector-length variants.
- Important symbols: same warning text, but the visible instruction set is narrower: `vfcmaddcph`, `vfcmulcph`, `vfmaddcph`, and `vfmulcph`. Scalar `*sh` forms are not covered here.
- Coverage details: tests register aliasing with plain, masked, and masked-zeroing forms; memory forms include large indexed operands, RIP-relative broadcasts, and VL-specific compressed-displacement limits such as `4064`/`2032` and `-1024`/`-512`, with broadcast counts reduced to `{1to8}` and `{1to4}`.
- Dependencies/integration: same stdout/stderr split as the full-width file. Its specific integration role is to ensure the warning logic applies consistently when AVX-512VL changes vector width and displacement scaling.
- Risks: like the full-width warning file, it is repetitive and tightly coupled to diagnostic wording. It also omits SAE/rounding variants, so VL warning coverage is narrower than the non-VL file.
- Study notes: this file is mainly about width-sensitive semantics. The changed displacement and broadcast limits are the most useful clues for how the VL encodings differ from the zmm/full-width forms.
