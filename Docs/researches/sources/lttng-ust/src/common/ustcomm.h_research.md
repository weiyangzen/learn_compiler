# Research: sources/lttng-ust/src/common/ustcomm.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/ustcomm.h`
- Purpose: internal protocol header for UST/sessiond communication, defining socket helpers, packed message layouts, limits, and registration APIs.
- Important symbols: timeout/listen/payload constants, `struct ustcomm_sock`, packed wire structs such as `lttng_ust_ctl_reg_msg`, `ustcomm_ust_msg_header`, `ustcomm_ust_reply`, notify message/reply structs, and function prototypes.
- Dependencies/configuration: depends on public UST ABI/control headers and uses static asserts to lock structure sizes.
- Integration role: binary contract for the control channel and notification path, especially schema registration and fd-passing limits.
- Risks: packed structure sizes and field order are ABI-critical; changing constants like payload limits or fd counts affects protocol behavior.
- Study notes: the static asserts and fixed-size padding unions are the clearest indication that this file is protocol, not just convenience declarations.
