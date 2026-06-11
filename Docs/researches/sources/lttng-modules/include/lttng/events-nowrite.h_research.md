# Research: sources/lttng-modules/include/lttng/events-nowrite.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/events-nowrite.h`
- Defines the “no-write” flavor of the CTF field macros by mapping public `ctf_*_nowrite` and `ctf_user_*_nowrite` forms to the lower-level `_ctf_*` backends with `_nowrite = 1`.
- It covers integers, arrays, sequences, strings, enums, network-endian variants, text/bitfield encodings, and user-memory variants.
- Integration role is to keep metadata/type handling consistent while suppressing actual payload writes, which is useful for sizing or schema-only passes in the tracepoint codegen pipeline.
- Risks/study notes: this file is pure macro policy. It only makes sense in the larger include choreography with `events-reset.h` and the underlying `_ctf_*` definitions.
