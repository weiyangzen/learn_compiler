# Research: sources/systemtap/mdfour.h

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/mdfour.h`
Purpose: public header for the MD4 state struct and API. Important symbols: `struct mdfour` fields `A/B/C/D`, `totalN`, `tail[64]`, `tail_len`; function prototypes for begin/update/result/one-shot hashing. Dependencies: `<stdint.h>`. Integration role: defines the binary/source interface for callers of `mdfour.c`. Risks/study notes: header exposes full mutable state layout, so callers can stack-allocate and stream updates, but that also freezes struct ABI for any consumers compiled against it.
