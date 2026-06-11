# Research: sources/lttng-tools/src/bin/lttng-sessiond/consumer-output.hpp

Source group: `group-007317-f71ce9b8f87d`
Grouped report: `Docs/researches/groups/group-007317-f71ce9b8f87d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/consumer-output.hpp`
Purpose: declaration for consumer output network URI setup helper.

Important symbols/configuration: exports `consumer_set_network_uri(const ltt_session::locked_ref&, consumer_output *, lttng_uri *)`.

Dependencies: needs session locking context and consumer/output URI structs.

Integration role: lower-level helper used by `cmd.cpp`’s `add_uri_to_consumer()` path when building local/network consumer destinations.

Risks: interface suggests mutation of `consumer_output` depends on session context; callers must ensure proper locking and consistent URI sequencing.

Study notes: this header is thin, but it marks `consumer_set_network_uri()` as part of the command/session output plumbing rather than a generic utility.
