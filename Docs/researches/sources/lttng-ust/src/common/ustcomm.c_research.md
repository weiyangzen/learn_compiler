# Research: sources/lttng-ust/src/common/ustcomm.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/ustcomm.c`
- Purpose: implements UNIX-socket transport between UST and sessiond/consumer, including plain messages, fd passing, registration messages, and event/enum/channel schema serialization.
- Important symbols: socket helpers (`ustcomm_connect_unix_sock`, `...create...`, `...listen...`, `...recv/send...`), app command helpers, `ustcomm_send_reg_msg`, and serializers/registrars for events, enums, channels, and optional counter keys.
- Dependencies/configuration: uses `ustcomm.h` wire structs, SCM_RIGHTS ancillary data, UST ctl/event/type metadata, fd tracker APIs, and dynamic-type/enum/session helpers.
- Integration role: this is the control-plane bridge from in-process UST objects to sessiond’s registration and management protocol, including serialization of nested field schemas into ctl wire representations.
- Risks: wire-format correctness is critical; many paths assume exact message sizes and packed layouts; payload/ancillary sizes are capped; serialization of nested/dynamic types is subtle and tightly coupled to the consumer-side decoder.
- Study notes: the most important local logic is the recursive field/type serialization (`count_*`, `serialize_*`) and the separation between transport-level I/O helpers and higher-level registration RPCs.
