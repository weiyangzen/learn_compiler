# Research: sources/lttng-tools/src/common/consumer/consumer-stream.cpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/consumer/consumer-stream.cpp`
- Purpose: central implementation of consumer stream lifecycle and subbuffer processing: stream creation/destruction, mmap/splice consumption, metadata synchronization, index emission, output rotation, metadata version handling, live-beacon behavior, and memory reclamation hooks.
- Important symbols/configuration: `consumer_stream_create()` wires per-stream callbacks into `read_subbuffer_ops`; metadata streams use different lock/consume/pre/post-consume paths than data streams; `consumer_stream_open_packet()` and `post_consume_open_new_packet()` handle rotation-time packet opening; `consumer_stream_metadata_set_version()` resets bucketized metadata state.
- Dependencies: large cross-cutting dependency surface: kernel ctl, UST consumer, relayd, index writing, trace chunks, metadata bucketization, URCU hash tables/lists, and the global `the_consumer_data.type`.
- Integration role: this is the execution core of the consumer side data path. It translates tracer subbuffers into disk/network output, keeps per-stream/channel statistics updated, coordinates metadata/data ordering, and owns stream teardown semantics.
- Risks: very lock-sensitive; stream/channel/global locks plus metadata rendezvous locks are mixed throughout. One visible logic risk is in `post_consume_check_metadata_rotate_ready()`: in the fallback path for tracers without the metadata coherency indicator, produced/consumed snapshots are read but never compared, so `is_metadata_coherent` may remain false unless `snapshot_ret == -ENODATA/-EAGAIN`; this looks incomplete. Another risk is the many behavior branches by consumer type/output/metadata flag, which makes regression coverage important.
- Study notes: read in slices, not top-to-bottom: (1) subbuffer consume path, (2) metadata sync/versioning, (3) stream lifecycle, (4) output/index rotation. The callback array assembled in `consumer_stream_create()` is the best map of runtime behavior.
