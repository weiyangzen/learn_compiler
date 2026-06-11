# Research: sources/llvm-project/llvm/test/MC/ELF/compress-debug-sections-zstd.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/compress-debug-sections-zstd.s`
zstd counterpart to the zlib test, with explicit checks for `ELFCOMPRESS_ZSTD`, compression-threshold behavior, and full decompression round-trip equivalence. It is especially useful for seeing how section-header overhead affects whether compression is worthwhile.
