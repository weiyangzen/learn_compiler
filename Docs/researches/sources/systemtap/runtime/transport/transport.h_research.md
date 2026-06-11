# Research: sources/systemtap/runtime/transport/transport.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/transport/transport.h`
- Purpose: internal transport interface and shared globals/prototypes for the runtime transport layer.
- Important symbols: buffer constants `STP_BUFFER_SIZE` and `STP_CTL_BUFFER_SIZE`; globals `_stp_nsubbufs`, `_stp_subbuf_size`, target pid fields, and procfs/debugfs selector flags; function prototypes for transport FS backends and relay callback plumbing; `enum _stp_transport_state`.
- Dependencies/config: includes `relay_compat.h` and `transport_msgs.h`; forward-declares `struct rchan_buf`.
- Integration role: common declaration surface for the textually-included transport implementation units and code such as `vsprintf.h`.
- Risks/study notes: many `static` declarations here assume single translation-unit inclusion style; this is not a normal standalone public header.
