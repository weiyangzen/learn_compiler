# Research: sources/perfetto/src/tracing/test/BUILD.gn

Source group: `group-007559-7742fb135689`
Grouped report: `Docs/researches/groups/group-007559-7742fb135689_research.md`

## `sources/perfetto/src/tracing/test/BUILD.gn`
GN build file defining tracing test support and integration test targets with feature gating.

Important symbols/configuration:
- Imports: `fuzzer.gni`, `perfetto.gni`, `test.gni`.
- `perfetto_unittest_source_set("test_support")`:
  - `testonly = true`.
  - public deps on exported test support and tracing-core test support.
  - private deps include protobuf targets, base/test support, tracing core/service.
  - source list includes shared-memory, fake-packet, traced-value helpers.
  - Conditionally adds mock consumer/producer infrastructure when `!is_win && !is_nacl`.
- `perfetto_unittest_source_set("tracing_integration_test")` guarded by `enable_perfetto_ipc && enable_perfetto_system_consumer`.
  - Adds IPC consumer/producer/service deps and platform tests, except `platform_unittest.cc` when `build_with_chromium`.
- `source_set("client_api_integrationtests")` guarded by `enable_perfetto_integration_tests`.
  - Pulls client API, experimental library, many trace/config proto deps, regex base library.
- `source_set("api_test_support")` aims to be self-contained and avoid leaking unrelated Perfetto deps; conditionally adds `test_helper` when IPC is enabled.

Dependencies and integration:
- This file is the manifest for how tracing tests are assembled across support code, service code, IPC backends, and proto variants (`cpp`, `lite`, `zero`).
- Feature flags strongly shape test surface: IPC/system-consumer/integration toggles and platform exclusions affect which code is built.

Risks:
- Conditional sources mean platform-specific gaps in coverage, especially Windows/NaCL and Chromium builds.
- Comments note known failing tests (`platform_unittest.cc`) on Chromium, so the build intentionally omits some coverage paths.
- The “self-contained” requirement for `api_test_support` is documented but not mechanically enforced here beyond curated deps.

Study notes:
- This file is useful for understanding test-layer dependency boundaries.
- The separate `cpp`, `lite`, and `zero` proto deps indicate tests exercise multiple serialization/runtime paths.
