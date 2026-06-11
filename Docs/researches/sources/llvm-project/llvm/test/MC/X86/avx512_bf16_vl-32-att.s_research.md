# Research: sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-32-att.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-32-att.s`
- Purpose: 32-bit AT&T syntax coverage for AVX-512 BF16 VL forms on `xmm`/`ymm`.
- Key coverage: `vcvtne2ps2bf16` for `xmm` and `ymm`, `vcvtneps2bf16`/alias printer forms (`vcvtneps2bf16x`, `...y` in checks), and `vdpbf16ps`.
- Important configuration: `i686` triple; broadcast widths scale with vector length (`{1to4}`, `{1to8}`).
- Notable behavior: printer differentiates some memory forms with `...x`/`...y` mnemonics to reflect VL source width.
- Integration role: verifies VL subsets and narrowing conversions separate from full `zmm` BF16 forms.
- Risks/study notes: this file is denser than the base BF16 files because vector length alters both accepted syntax and broadcast semantics.
