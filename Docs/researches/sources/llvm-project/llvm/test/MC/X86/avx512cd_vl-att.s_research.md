# Research: sources/llvm-project/llvm/test/MC/X86/avx512cd_vl-att.s

Source group: `group-006976-2a0d96ea7cef`
Grouped report: `Docs/researches/groups/group-006976-2a0d96ea7cef_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512cd_vl-att.s`
- Purpose: coverage companion for AVX-512CD with AVX-512VL enabled, validating `xmm` and `ymm` encodings rather than only `zmm`.
- Important symbols/configuration: same `llvm-mc` + `FileCheck` harness. Main symbols are `vplzcntq`, `vplzcntd`, `vpconflictq`, `vpconflictd`, plus `vpbroadcastmw2d`.
- Dependencies: same X86 MC/EVEX/FileCheck stack, but this file specifically depends on correct handling of VL-dependent EVEX length bits and mask-register source encoding for `vpbroadcastmw2d`.
- Integration role: confirms that the same instruction families encode correctly across narrower vector widths, with width-specific broadcast factors like `{1to2}`, `{1to4}`, and `{1to8}` and corresponding displacement cutoffs such as `2032/2048` for 128-bit qword tuple cases and `4064/4096` for 256-bit forms.
- Risks: still encoder-only coverage; no negative tests for rejected forms. Canonical text output matters here too, so printer changes can break tests without changing encoding.
- Study notes: this file is useful for learning how EVEX length selection changes between `xmm` (`0x08`-style prefixes) and `ymm` (`0x28`-style prefixes), and how broadcast tuple size shrinks with narrower VL forms.
