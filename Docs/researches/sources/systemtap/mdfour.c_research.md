# Research: sources/systemtap/mdfour.c

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/mdfour.c`
Purpose: standalone MD4 implementation used for SMB-style authentication hashing. Important symbols: round macros `F/G/H`, `ROUND1/2/3`, internal helpers `mdfour64`, `copy64`, `copy4`, streaming API `mdfour_begin`, `mdfour_update`, `mdfour_result`, one-shot `mdfour`. Dependencies: `stdint.h` types from `mdfour.h`, `memcpy`/`memset`. Integration role: reusable C utility implementation, likely consumed where legacy MD4 digests are required. Risks/study notes: code is intentionally simple, not hardened or optimized; `totalN` is 32-bit and the bit-length encoding uses only 32 bits, so very large-message handling diverges from full MD4 length semantics.
