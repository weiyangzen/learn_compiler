# Research: sources/llvm-project/llvm/test/MC/X86/avx512vl_gfni-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vl_gfni-att.s`
- Purpose: `llvm-mc`/`FileCheck` coverage for AVX-512VL GFNI encodings in AT&T syntax, specifically `vgf2p8affineinvqb`, `vgf2p8affineqb`, and `vgf2p8mulb`.
- Important configuration: `-triple x86_64-unknown-unknown --show-encoding`; exercises XMM and YMM forms, immediate operands (`$7`), mask forms (`{%k2}`), and memory broadcast forms like `{1to2}`/`{1to4}`.
- Dependencies/integration: depends on X86 MC parser, EVEX encoder, register/mask parsing, displacement compression rules, and FileCheck string matching.
- Integration role: regression net for AVX-512VL GFNI operand ordering and EVEX bits across register, memory, masked, and broadcasted forms.
- Risks/study notes: broad displacement coverage suggests sensitivity to compressed-disp scaling by vector width; the file is encoding-centric only, so semantic execution behavior is intentionally untested.
