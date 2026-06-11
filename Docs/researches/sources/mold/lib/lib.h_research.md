# Research: sources/mold/lib/lib.h

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/lib.h`
- Purpose: central shared header for utility code, data structures, algorithms, and forward declarations used across mold.
- Important symbols: hashing helpers, `Counter`, `Timer`/`TimerRecord`, alignment/bit/ULEB/SLEB helpers, `ConcurrentMap`, `HyperLogLog`, `AhoCorasick`, `MultiGlob`, `Glob`, demangle/compress/tar/random declarations.
- Dependencies/integration: pulls in TBB, filesystem, mmap/platform headers, bundled xxHash, and internal headers `atomics.h`, `integers.h`, `bitvector.h`; effectively the common infrastructure surface for the linker.
- Risks/study notes: `ConcurrentMap` is performance-critical and capacity-sensitive, aborting on saturation; many helpers assume power-of-two alignment or relaxed atomics semantics; this header is dense and worth studying before architecture backends.
