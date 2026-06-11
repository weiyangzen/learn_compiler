# Research: sources/perfetto/include/perfetto/public/protos/trace/trigger.pzc.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/public/protos/trace/trigger.pzc.h`
Small C schema header for `Trigger` with `trigger_name`, `producer_name`, and `trusted_producer_uid`. It depends only on `pb_macros.h` and is referenced from `TracePacket` for both `trigger` and `clone_snapshot_trigger`. Integration role is representing trigger-origin metadata in traces/config-driven flows. Risk is low, but the trusted UID field is security-relevant metadata rather than user-controlled display text.
