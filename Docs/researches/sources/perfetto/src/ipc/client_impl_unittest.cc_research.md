# Research: sources/perfetto/src/ipc/client_impl_unittest.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/ipc/client_impl_unittest.cc`
- Purpose: end-to-end-ish tests for `ClientImpl` using a fake host, fake generated proxy, and `TestTaskRunner`.
- Important symbols/config: `FakeHost` simulates bind/invoke replies, streaming replies, suppressible replies, and FD passing; tests cover bind/invoke success, streaming, drop-reply flag, disconnect races, bind queuing, duplicate binding, and host-unreachable cases.
- Dependencies/integration: ties together `ClientImpl`, `UnixSocket`, `BufferedFrameDeserializer`, temp files, generated test protos, and gMock sequencing.
- Risks/study notes: this file documents IPC semantics more clearly than the implementation, especially callback dropping on destroyed proxies/clients and expected disconnect propagation.
