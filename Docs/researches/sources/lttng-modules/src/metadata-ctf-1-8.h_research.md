# Research: sources/lttng-modules/src/metadata-ctf-1-8.h

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/metadata-ctf-1-8.h`
Public prototypes for CTF 1.8 metadata serialization.

Important symbols:
`lttng_session_metadata_statedump_ctf_1_8()`
`lttng_channel_metadata_statedump_ctf_1_8()`
`lttng_event_recorder_metadata_statedump_ctf_1_8()`

Dependencies and integration:
Requires LTTng session/channel/event internal types and assumes callers hold `sessions_mutex`.

Risks/study notes:
Pure interface header; locking requirement is the main contract.
