# Research: sources/lttng-modules/include/lttng/events-write.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/events-write.h`
- Defines the normal “write payload” flavor of the CTF field macros by mapping `ctf_*` and `ctf_user_*` to `_ctf_*` backends with `_nowrite = 0`.
- It provides the standard scalar, array, sequence, string, enum, text, network-endian, and bitfield forms, plus a large set of `*_type` convenience wrappers for type-only schema declarations.
- Compared with `events-nowrite.h`, this is the data-emitting path used by ordinary tracepoint field definitions.
- Integration role is core trace payload generation: the syscall tracepoint headers and other instrumentation headers expand through these macros to describe what gets recorded.
- Risks/study notes: this is macro plumbing rather than executable logic, but it is ABI-relevant because it determines field encoding choices. Compare it directly with `events-nowrite.h` to understand how LTTng separates schema description from actual buffer writes.
