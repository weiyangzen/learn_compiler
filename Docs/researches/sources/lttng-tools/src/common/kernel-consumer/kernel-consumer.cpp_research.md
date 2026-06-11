# Research: sources/lttng-tools/src/common/kernel-consumer/kernel-consumer.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/kernel-consumer/kernel-consumer.cpp`
- Purpose: implements the kernel-side consumer daemon logic: snapshotting, metadata handling, stream setup, subbuffer extraction, and command processing from sessiond.
- Important symbols/config: snapshot helpers (`lttng_kconsumer_take_snapshot`, `*_get_*_snapshot`), `lttng_kconsumer_recv_cmd`, metadata sync, subbuffer extraction helpers, `lttng_kconsumer_set_stream_ops`, and `lttng_kconsumer_on_recv_stream`. Command handling covers channel/stream add, relayd setup, snapshots, rotation, clear, trace chunk lifecycle, and packet opening.
- Dependencies/integration/risks: deeply integrated with kernel control ioctls, generic consumer infrastructure, trace chunks, relayd, health reporting, live mode, and index/metadata handling. Key study areas are output mode split (`MMAP` vs splice), metadata coherency support probing, and snapshot fallback behavior for older kernels. Risks are concurrency-heavy: many code paths assume specific lock/RCU ordering, and older kernel feature fallbacks deliberately weaken behavior.
