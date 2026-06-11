# Research: sources/lttng-modules/src/metadata-ctf-2.h

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/metadata-ctf-2.h`
Public prototypes for CTF 2 metadata serialization.

Important symbols:
`lttng_session_metadata_statedump_ctf_2()`
`lttng_channel_metadata_statedump_ctf_2()`
`lttng_event_recorder_metadata_statedump_ctf_2()`

Dependencies and integration:
Same role as the CTF 1.8 header, but for the JSON-based format.

Risks/study notes:
Locking and atomic metadata-transaction assumptions mirror the 1.8 API.
