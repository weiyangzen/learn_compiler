# Research: sources/perfetto/ui/src/base/hash.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/hash.ts`
- Purpose: string hashing plus SHA-1 helpers.
- Important symbols: `hash`, `sha1`, `digestToHex`.
- Dependencies: `TextEncoder`, `crypto.subtle`.
- Integration role: lightweight bucketing/hash use plus cryptographic digest support for uploads/content-addressing.
- Risks: `hash` is a non-cryptographic 32-bit algorithm and may produce negatives before `Math.abs`; `sha1` accepts `ArrayBuffer` but not typed-array views despite doc wording mentioning ArrayBuffer(View).
- Study notes: `digestToHex` is shared with streaming uploader code.
