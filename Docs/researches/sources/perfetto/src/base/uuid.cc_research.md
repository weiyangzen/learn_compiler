# Research: sources/perfetto/src/base/uuid.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/uuid.cc`
- Purpose: generates and formats Perfetto UUIDs; intentionally not RFC4122-compliant because some call sites overwrite LSB bits for trace lookup convenience.
- Important symbols/config: `Uuidv4()` seeds `std::seed_seq` from boot time, wall time, code ASLR, and stack ASLR; `Uuid::ToPrettyString()` formats bytes in reversed storage order into canonical hex-with-dashes text.
- Dependencies/integration: uses `GetBootTimeNs`, `GetWallTimeNs`, and `ArraySize`; relies on `Uuid` storage/layout from `perfetto/ext/base/uuid.h`.
- Risks/study notes: entropy is collision-avoidance oriented, not cryptographic. The byte-order reversal in `ToPrettyString()` is important when comparing storage vs printed form.
