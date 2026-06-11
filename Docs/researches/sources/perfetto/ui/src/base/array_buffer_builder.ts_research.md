# Research: sources/perfetto/ui/src/base/array_buffer_builder.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/array_buffer_builder.ts`
- Purpose: token-based builder for assembling binary payloads into a contiguous `ArrayBuffer`.
- Important symbols/config: `ArrayBufferToken = string | number | Uint8Array`; helpers `tokenLength()` and `insertToken()`; `ArrayBufferBuilder.append()` collects tokens and `toArrayBuffer()` materializes the buffer.
- Dependencies/integration: uses `@protobufjs/utf8` for UTF-8 sizing/writing, `assertTrue` for invariants, and `isString` from `object_utils`; numbers are encoded as 32-bit little-endian unsigned integers.
- Risks/study notes: the docstring says strings are ASCII, but the implementation actually supports UTF-8; numeric tokens are limited to `0..0xffffffff`, so signed/64-bit values need separate handling.
