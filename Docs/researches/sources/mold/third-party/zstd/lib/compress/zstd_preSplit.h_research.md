# Research: sources/mold/third-party/zstd/lib/compress/zstd_preSplit.h

Source group: `group-007438-6fafc94016c0`
Grouped report: `Docs/researches/groups/group-007438-6fafc94016c0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_preSplit.h`
- Purpose: Public internal header for the pre-splitting heuristic.
- Important symbols/config:
  - `ZSTD_SLIPBLOCK_WORKSPACESIZE 8208`.
  - Declares `ZSTD_splitBlock()` and documents strict preconditions: `level` 0..4, aligned workspace, minimum workspace size, and `blockSize == 128 KB`.
- Dependencies: Only requires `stddef.h`.
- Integration role: Minimal API contract for callers that want an internal split-point hint before compressing a block.
- Risks:
  - The macro/header spell “SLIPBLOCK” while the implementation names are “splitBlock”; this is benign but easy to misread.
  - API currently assumes fixed block size, limiting reuse.
- Study notes: Use this header mainly to confirm workspace and block-size constraints before reading the heuristic implementation.
