# Research: sources/mold/third-party/zstd/contrib/pzstd/SkippableFrame.cpp

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/SkippableFrame.cpp`
- Purpose: implementation of pzstd’s 12-byte per-frame metadata header carrying the size of the following compressed frame.
- Important symbols/deps: constructor writes little-endian fields with `MEM_writeLE32`; `tryRead()` validates magic number and payload-size field before returning frame size. Depends on `mem.h` and `ByteRange`.
- Risks/study notes: this is pzstd-specific framing, not generic zstd framing. Readers that do not understand the skippable marker must ignore it or fall back to non-parallel decode.
