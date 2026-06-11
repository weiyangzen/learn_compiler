# Research: sources/mold/third-party/zstd/lib/common/huf.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/huf.h`
- Purpose/role: main Huffman codec header for zstd’s entropy layer, exposing bounds, workspace sizes, repeat-table modes, table read/write APIs, and decompression entry points. Important configuration includes `HUF_TABLELOG_MAX`, `HUF_WORKSPACE_SIZE`, `HUF_flags_e`, and static DTable/CTable sizing macros.
- Risks/study notes: this header is API-dense and mixes compression heuristics, workspace contracts, and decoder selection knobs. `HUF_flags_bmi2`, `HUF_flags_disableAsm`, and `HUF_flags_disableFast` are especially relevant when tracing platform-specific decode behavior.
