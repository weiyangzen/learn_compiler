# Research: sources/lttng-ust/src/common/utils.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/utils.h`
- Purpose: utility declarations plus architecture-aware bit-scan and “count order” helpers.
- Important symbols: `lttng_ust_read`, `lttng_ust_fls_u32/u64/ulong`, `lttng_ust_get_count_order_u32/u64/ulong`.
- Dependencies/configuration: uses architecture macros from `lttng/ust-arch.h` and `CAA_BITS_PER_LONG`; provides x86/amd64 asm fast paths with portable fallbacks.
- Integration role: supports size/order calculations used elsewhere, e.g. activity timestamp bit sizing in ringbuffer code.
- Risks: inline asm paths are arch-specific; fallback logic assumes standard integer widths; header guard closes with bare `#endif`, so consumers must rely on current source exactness.
- Study notes: `get_count_order_*` computes ceil(log2(count)), which is the semantic detail relevant to ringbuffer timestamp compression heuristics.
