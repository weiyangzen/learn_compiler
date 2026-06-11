# Research: sources/perfetto/protos/perfetto/common/commit_data_request.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/commit_data_request.proto`
- Purpose: IPC schema for producers committing shared-memory trace chunks and patches to the tracing service.
- Important symbols: `ChunksToMove`, `ChunkToPatch`, nested `Patch`, `flush_request_id`.
- Dependencies: shared-memory buffer/chunk ABI described in comments, including emulation mode for non-shmem transports.
- Integration role: core producer-to-service data path for trace payload movement and out-of-band patching.
- Risks: highly stateful semantics; `chunk_incomplete` only applies in shmem emulation; comments document versioned behavior and ordering guarantees (`chunks_to_move` before `chunks_to_patch`).
- Study notes: this is protocol surface, not just trace content schema, so compatibility is especially sensitive.
