# Research: sources/mold/third-party/xxhash/tests/collisions/hashes.h

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/collisions/hashes.h`
Purpose: collision-tester hash registry and normalization layer. Important symbols: `UniHash` union for 64/128-bit storage, wrappers for XXH3/64/128/32 and dummy hash, `hashDescription`, and global `hashfnTable`. Dependencies: `xxhash.h` with `XXH_INLINE_ALL`, plus `dummy.h`. Integration role: lets the collision tester treat multiple hash widths uniformly. Risks/study notes: 32-bit hashes are widened into `uint64_t`; 128-bit variants can be tested whole or by high/low 64-bit halves.
