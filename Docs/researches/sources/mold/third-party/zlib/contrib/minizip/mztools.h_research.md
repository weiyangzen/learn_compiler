# Research: sources/mold/third-party/zlib/contrib/minizip/mztools.h

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/mztools.h`
- Purpose: public declaration for the recovery helper in `mztools.c`.
- Important symbols: `unzRepair` prototype and C linkage guards.
- Dependencies/config: includes `zlib.h` and `unzip.h`.
- Integration role: small optional extension header layered on top of the unzip API surface.
- Risks: no separate feature macros or versioning guards beyond standard includes.
- Study notes: public API is intentionally tiny; all semantics are encoded in the `unzRepair` comment.
