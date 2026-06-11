# Research: sources/perfetto/ui/src/core/fake_trace_impl.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/fake_trace_impl.ts`
- Purpose: testing utility for bootstrapping `AppImpl` once and constructing a minimal `TraceImpl` backed by a fake engine.
- Important symbols: `initializeAppImplForTesting`, `createFakeTraceImpl`, `FakeEngine`, and `FakeTraceImplArgs.allowQueries`.
- Dependencies/integration: wires in `SettingsManagerImpl`, `InMemoryStorage`, startup-command schemas, timeline defaults, and `TraceImpl`.
- Risks/study notes: `FakeEngine.rpcSendRequestBytes` throws unless `allowQueries` is true, catching accidental query execution in tests; singleton `AppImpl` init is guarded by module-level `appImplInitialized`.
