# Research: sources/mold/third-party/zstd/lib/common/mem.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/mem.h`
- Purpose/role: foundational portability layer for integer typedefs, endianness detection, unaligned loads/stores, and byteswaps. Key exported internal helpers are `MEM_read*`, `MEM_write*`, little-/big-endian variants, `MEM_swap32/64`, and architecture queries like `MEM_isLittleEndian()`.
- Risks/study notes: `MEM_FORCE_MEMORY_ACCESS` selects between portable `memcpy`, aligned-attribute access, or direct aliasing; that choice can materially affect correctness/performance on strict-alignment targets. Nearly all compression and entropy code depends on these primitives, making this one of the highest-leverage files to understand.
