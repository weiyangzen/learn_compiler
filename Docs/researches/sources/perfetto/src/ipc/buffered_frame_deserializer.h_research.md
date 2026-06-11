# Research: sources/perfetto/src/ipc/buffered_frame_deserializer.h

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/ipc/buffered_frame_deserializer.h`
- Purpose: public interface and design notes for the IPC frame deserializer.
- Important symbols/config: `ReceiveBuffer`, `BeginReceive`, `EndReceive`, `PopNextFrame`, `Serialize`; default capacity is `kIPCBufferSize`.
- Dependencies/integration: shared by IPC host and client; ties wire format to protobuf `IPCFrame`.
- Risks/study notes: header comment is unusually valuable: it states the stream-fragmentation problem, desired invariants, and why a virtually contiguous paged buffer is used instead of scattered reads.
