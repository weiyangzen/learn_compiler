# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mimg.s

Source group: `group-006898-72837bbb2f27`
Grouped report: `Docs/researches/groups/group-006898-72837bbb2f27_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mimg.s`
- Purpose: main cross-generation MIMG conformance file, mixing positive encodings and negative diagnostics from SI through GFX9.
- Important configuration: multiple RUN lines split by GPU family and by encode-vs-error mode; prefixes like `SICI`, `VI`, `GFX89`, `GFX9`, `NOSICI`, `NOVI`, `NOGFX9` capture architectural differences.
- Important symbols/coverage: image load/store/sample/atomic/gather instructions; modifiers `dmask`, `tfe`, `glc`, `slc`, `r128`, `lwe`, `da`, `d16`, `a16`; packed vs unpacked `d16`; PCK variants; and register tuple width normalization (`v237`, `v[237:240]`, etc.).
- Dependencies/integration: this is the central AMDGPU MIMG assembler regression suite. It validates parser normalization, feature gating, encoding fields, and target-specific operand rules in one place.
- Risks/study notes: several `FIXME` comments explicitly note tests that are semantically imperfect because `r128` assumes a 128-bit `SRSRC`. That makes the file especially important when refactoring validation order: some “correct” behavior here is knowingly shaped by legacy syntax quirks.
