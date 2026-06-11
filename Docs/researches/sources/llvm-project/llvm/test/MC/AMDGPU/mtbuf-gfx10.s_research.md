# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mtbuf-gfx10.s

Source group: `group-006898-72837bbb2f27`
Grouped report: `Docs/researches/groups/group-006898-72837bbb2f27_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mtbuf-gfx10.s`
- Purpose: broad GFX10 MTBUF syntax/encoding test covering legacy numeric `format:` syntax, symbolic split `dfmt/nfmt` syntax, unified `BUF_FMT_*` syntax, and corresponding error handling.
- Important configuration: `gfx1010` encoding checks use `GFX10`; failure checks use `GFX10-ERR`. The file mixes positive legacy-format tests, negative legacy syntax tests, positive symbolic-format tests, negative symbolic-format tests, and positive/negative unified-format tests.
- Important symbols/coverage: `tbuffer_load/store_format_{x,xy,xyz,xyzw}`, `d16` forms, `idxen`, `offen`, `glc`, `slc`, `dlc`, `a16`, scalar vs immediate offsets, `BUF_DATA_FORMAT_*`, `BUF_NUM_FORMAT_*`, and unified `BUF_FMT_*`.
- Dependencies/integration: exercises MTBUF parser evolution on GFX10, especially format-name resolution, expression parsing inside `format:`, mapping symbolic format pairs to unified hardware encodings, and encoder bit placement.
- Risks/study notes: this file is both parser and encoder documentation. It is especially valuable because it records accepted backward-compatible syntax forms and expected rejection modes for malformed format lists. The many accepted synonyms also make it brittle: small parser changes can break user-facing compatibility even if encoding logic is untouched.
