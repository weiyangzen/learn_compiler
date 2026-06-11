# Research: sources/mold/third-party/zstd/contrib/seekable_format/examples/Makefile

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/seekable_format/examples/Makefile`
- Purpose: example build script for several seekable-format demos.
- Important symbols/deps: builds against `../zstdseek_compress.c`, `../zstdseek_decompress.c`, and `libzstd.a`; targets include sequential and parallel compression/decompression demos.
- Risks/study notes: assumes `libzstd.a` already builds from the sibling library tree. `parallel_*` link `-pthread`.
