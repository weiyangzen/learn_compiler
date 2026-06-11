# Research: sources/perfetto/test/android_integrationtest.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/test/android_integrationtest.cc`
Android-only end-to-end test for the `android.power` data source. It starts required services/producers, enables tracing with serialized `AndroidPowerConfig`, waits for completion, and asserts battery packets exist with sane capacity bounds; integration relies on `TestHelper` and generated config/trace protos.
