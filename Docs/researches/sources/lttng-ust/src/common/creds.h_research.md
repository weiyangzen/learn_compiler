# Research: sources/lttng-ust/src/common/creds.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/creds.h`
Purpose: credential sentinel constants. It defines `INVALID_UID` and `INVALID_GID` as `(uid_t)-1` and `(gid_t)-1`, mirroring kernel-style invalid IDs. Integration role is minor but useful for API/state initialization. Study note: there is no behavior here, only canonical sentinel values.
