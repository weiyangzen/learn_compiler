# Research: sources/lttng-tools/src/bin/lttng-sessiond/consumer-destination-type.hpp

Source group: `group-007317-f71ce9b8f87d`
Grouped report: `Docs/researches/groups/group-007317-f71ce9b8f87d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/consumer-destination-type.hpp`
Purpose: defines the consumer output destination kind enum.

Important symbols/configuration: `enum consumer_dst_type { CONSUMER_DST_LOCAL, CONSUMER_DST_NET }`.

Dependencies: standalone.

Integration role: tiny shared type used across session/consumer/rotation/snapshot code to branch between filesystem-local output and relayd/network output behavior.

Risks: binary/ABI-sensitive if persisted or serialized elsewhere; the enum is intentionally minimal and central to many switch paths.

Study notes: this small type has outsized impact because many command paths in `cmd.cpp` pivot on exactly these two destination modes.
