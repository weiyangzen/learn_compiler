# Research: sources/perfetto/src/perfetto_cmd/BUILD.gn

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/BUILD.gn`
- Purpose: build graph for Perfetto CLI binaries and their test/proto targets.
- Important configuration: defines executables `perfetto` and `trigger_perfetto`; reusable source sets `perfetto_cmd`, `trigger_perfetto_cmd`, `trigger_producer`, `bugreport_path`; generated proto target `protos_@TYPE@`; unit test target `unittests`.
- Dependencies/integration: `perfetto_cmd` pulls in tracing IPC consumer code, config/common protos, proto text conversion, and Android-only lazy loader support; `trigger_perfetto_cmd` is producer-side only. `assert_no_deps` blocks accidental `trace_processor` linkage and optionally Abseil linkage in standalone/generator builds.
- Risks/study notes: Android-specific source inclusion (`perfetto_cmd_android.cc`) means behavior differs materially by platform; the file also documents the intentional binary split between full CLI and restricted trigger-only helper.
