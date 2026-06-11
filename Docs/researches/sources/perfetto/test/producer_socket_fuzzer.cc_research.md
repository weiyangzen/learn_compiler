# Research: sources/perfetto/test/producer_socket_fuzzer.cc

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/producer_socket_fuzzer.cc`
- Purpose: libFuzzer entrypoint that sends arbitrary bytes to the producer socket to fuzz IPC/shared-memory setup paths.
- Important symbols: `FakeEventListener`, `FuzzSharedMemory`, `LLVMFuzzerTestOneInput`. `OnConnect` immediately `Send`s the fuzz buffer then trips a task-runner checkpoint.
- Dependencies/integration: depends on `base::UnixSocket`, `base::TestTaskRunner`, and `TestHelper::StartServiceIfRequired()` to stand up a tracing service before connecting.
- Risks/study notes: this is a very shallow harness: it only exercises connect/send behavior, assumes connect succeeds, and treats disconnect/data callbacks as fatal. Coverage is limited to server-side parsing reachable from initial socket input.
