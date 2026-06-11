# Research: sources/mold/third-party/zstd/contrib/linux-kernel/zstd_common_module.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/zstd_common_module.c`
- Purpose: Linux kernel module exporting zstd common/error/Huffman/FSE symbols shared by compressor and decompressor modules.
- Important symbols/deps: exports `FSE_readNCount`, `HUF_readStats`, `HUF_readStats_wksp`, `ZSTD_isError`, `ZSTD_getErrorName`, `ZSTD_getErrorCode`; includes internal zstd headers plus `<linux/module.h>`.
- Risks/study notes: this is ABI surface for other kernel modules, so symbol naming and licensing (`EXPORT_SYMBOL_GPL`, `MODULE_LICENSE("Dual BSD/GPL")`) matter. `#undef ZSTD_isError` is required because upstream internal headers may macro-define it.
