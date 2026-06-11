# Research: sources/mold/third-party/zstd/lib/compress/clevels.h

Source group: `group-007436-9b9891c7eb32`
Grouped report: `Docs/researches/groups/group-007436-9b9891c7eb32_research.md`

## `sources/mold/third-party/zstd/lib/compress/clevels.h`
Purpose: static lookup table of predefined compression parameters for zstd compression levels across source-size buckets.

Important symbols/configuration:
- `ZSTD_MAX_CLEVEL 22`
- `ZSTD_defaultCParameters[4][ZSTD_MAX_CLEVEL+1]`
  - 4 source-size regimes:
    - default: `> 256 KB`
    - `<= 256 KB`
    - `<= 128 KB`
    - `<= 16 KB`
- Each entry is a `ZSTD_compressionParameters` tuple, annotated in comments as `W, C, H, S, L, TL, strat`.
- Strategies range from `ZSTD_fast` through `ZSTD_btultra2`.
- Index 0 in each row is the “base for negative levels”.

Dependencies:
- `../zstd.h` with `ZSTD_STATIC_LINKING_ONLY` to expose `ZSTD_compressionParameters`.

Integration role:
- Encodes zstd’s default compression-level policy without runtime tuning logic.
- Likely consumed by higher-level parameter selection code to map user-facing levels to algorithmic knobs.

Risks:
- This table is highly behavior-defining: small changes can materially alter speed, memory, and ratio.
- Source-size bucket boundaries are embedded policy; callers must choose the correct row elsewhere.
- Static header definition means every includer gets its own copy unless optimized away.

Study notes:
- This is policy data, not algorithm implementation.
- Good place to study how zstd escalates from fast/hash-chain modes to binary-tree optimal parsing at higher levels.
