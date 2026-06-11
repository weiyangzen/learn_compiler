# Research: sources/lttng-tools/src/vendor/msgpack/fbuffer.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/fbuffer.h`
- Purpose: `FILE *` write adaptor for the msgpack packer callback interface.
- Important symbols/config: single inline function `msgpack_fbuffer_write(void *data, const char *buf, size_t len)` writes one block with `fwrite` and returns `0`/`-1`.
- Dependencies/integration/risk: depends only on stdio/assert; it plugs a `FILE *` sink into `msgpack_packer`. Risk is minimal but callback assumes `data` is a valid `FILE *` and does no retry/partial-write handling beyond `fwrite(...,1,...)`.
