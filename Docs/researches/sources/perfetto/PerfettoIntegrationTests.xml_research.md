# Research: sources/perfetto/PerfettoIntegrationTests.xml

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/PerfettoIntegrationTests.xml`
- Purpose: Tradefed test config for running native `perfetto_integrationtests` on Android devices.
- Important configuration: tags the suite as `apct` and `apct-native`; uses `PushFilePreparer` with cleanup enabled; pushes the binary to `/data/local/tests/unrestricted/perfetto_integrationtests`.
- Dependencies: depends on Tradefed classes `PushFilePreparer` and `GTest`, and on a built artifact named `perfetto_integrationtests`.
- Integration role: connects Perfetto’s native integration test binary into Android test infrastructure rather than Bazel/GN local execution.
- Risks: the config assumes device filesystem access to `/data/local/tests/unrestricted` and a matching produced binary name. No sharding, args, or environment customization are visible here.
- Study notes: this is thin orchestration only; test behavior comes from the native binary, not from this XML.
