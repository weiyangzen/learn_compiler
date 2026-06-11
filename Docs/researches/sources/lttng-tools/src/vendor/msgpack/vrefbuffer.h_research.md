# Research: sources/lttng-tools/src/vendor/msgpack/vrefbuffer.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/vrefbuffer.h`
- Purpose: public declarations and inline helpers for the vectored reference buffer sink.
- Important symbols/config: portable `msgpack_iovec` typedef, `msgpack_vrefbuffer` layout, defaults `MSGPACK_VREFBUFFER_REF_SIZE` and `MSGPACK_VREFBUFFER_CHUNK_SIZE`, inline writer choosing copy-vs-ref by `len < ref_size`, and vector accessors.
- Dependencies/integration/risk: depends on `zone.h` for export/types and platform `iovec` headers when available; caller must preserve referenced memory until vectors are consumed.
