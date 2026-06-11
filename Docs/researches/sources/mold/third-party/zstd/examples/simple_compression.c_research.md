# Research: sources/mold/third-party/zstd/examples/simple_compression.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/examples/simple_compression.c`
- Purpose/role: minimal one-file whole-buffer compression example using `ZSTD_compress()`. Core steps are load whole file, allocate `ZSTD_compressBound()`, compress at level `1`, and save `filename.zst`.
- Risks/study notes: simplest API path but least scalable because it reads the entire source into memory and allocates worst-case output space. Good baseline before studying context reuse or streaming variants.
