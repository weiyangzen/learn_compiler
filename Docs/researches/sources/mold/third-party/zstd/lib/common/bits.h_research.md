# Research: sources/mold/third-party/zstd/lib/common/bits.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/bits.h`
- Purpose/role: portable bit-operations utility layer for trailing/leading zero counts, high-bit lookup, byte-common-prefix counting, and rotate-right helpers. It uses compiler intrinsics when available and De Bruijn fallbacks otherwise; notable exported internal helpers are `ZSTD_countTrailingZeros32/64()`, `ZSTD_countLeadingZeros32/64()`, `ZSTD_NbCommonBytes()`, and `ZSTD_highbit32()`.
- Risks/study notes: nearly every function asserts nonzero input, so callers must uphold that contract. Endianness-sensitive `ZSTD_NbCommonBytes()` is a core primitive for match finding and entropy parsing, so understanding it helps explain cross-platform codec behavior.
