# Research: sources/mold/third-party/zlib/contrib/puff/puff.h

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/puff/puff.h`
- Purpose: tiny public interface for `puff()`.
- Important symbols: `NIL` sentinel for scan/no-output mode and `int puff(unsigned char *dest, unsigned long *destlen, const unsigned char *source, unsigned long *sourcelen)`.
- Dependencies/config: standalone header with no zlib includes; assumes callers provide standard integer-compatible C types.
- Integration role: isolates `puff` as a reusable single-function decoder for tests, tools, or bootstrap environments.
- Risks: API uses `unsigned long` lengths, so caller assumptions about width matter on LLP64/LP64 targets.
- Study notes: behavior details are intentionally deferred to `puff.c`; this header is only the ABI surface.
