# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/compress-sections.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/compress-sections.s`
Purpose: comprehensive ELF section-compression test covering glob matching, zlib/zstd, relocation-section flag propagation, decompression precedence, already-compressed behavior, and CLI parse errors. Important symbols/configuration: object built from assembly with alloc/nonalloc sections, relocations, `.debug_str`, multiple `--compress-sections` patterns, and many `llvm-readelf`/`cmp` checks. Dependencies/integration: exercises most of `llvm-objcopy`’s ELF compression pipeline plus reader tooling interaction (`llvm-readelf -z/-r`). Risks/study notes: especially important are the rules “`--decompress-debug-sections` wins”, “negative patterns unsupported”, and “already-compressed section ignores request for another format.”
