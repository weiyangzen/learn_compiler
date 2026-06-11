# Research: sources/perfetto/src/ipc/test/ipc_integrationtest.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/test/ipc_integrationtest.cc`
Purpose: full-stack IPC integration test from `Host` to generated `GreeterProxy` over real sockets or Fuchsia socket pairs. It validates generated stub/proxy interoperability, not just raw frame transport.

Important symbols: `MockGreeterService` derives from generated `::ipc_test::gen::Greeter`; `MockEventListener` checks proxy connect/disconnect; client binds service via `Client::BindService(svc_proxy->GetWeakPtr())`. Test exercises typed deferred replies for `SayHello` and `WaveGoodbye`.

Dependencies: `Client`, `Host`, `TestTaskRunner`, generated `.gen.h` and `.ipc.h`, GMock. Integration role: sanity-checks the entire codegen + runtime stack. Risks/study notes: only happy-path RPCs are covered here; no streaming or FD transfer coverage in this end-to-end layer.
