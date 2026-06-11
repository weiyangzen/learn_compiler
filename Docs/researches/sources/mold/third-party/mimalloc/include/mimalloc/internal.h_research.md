# Research: sources/mold/third-party/mimalloc/include/mimalloc/internal.h

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/include/mimalloc/internal.h`
Large internal header exposing allocator-private APIs, compiler hints, inline helpers, and cross-module contracts. Important content includes declarations for subsystem internals (`options`, `random`, `init`, `os`, `arena`, `segment`, `page`, `heap`, `stats`, `alloc`), branch prediction helpers, error codes, alignment/math helpers, page/segment navigation, guarded-allocation logic, freelist pointer encoding/decoding, commit-mask helpers, NUMA helpers, bit-scan utilities, and memcpy optimizations. It depends on internal `types.h`/`track.h` and ties nearly every implementation file together; integration role is effectively the allocator’s internal ABI. Risks are correspondingly high: lots of performance-critical inline logic, hard invariants, security-sensitive freelist encoding, and tight coupling to structure layout from unseen internal types.
