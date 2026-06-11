# Research: sources/perfetto/src/base/version.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/version.cc`
- Purpose: exposes runtime version strings, optionally backed by generated build metadata.
- Important symbols/config: `PERFETTO_VERSION_GEN` toggles inclusion of `perfetto_version.gen.h`; `GetVersionString()` lazily formats `"Perfetto <code> (<scm_revision>)"` into a leaked static heap buffer.
- Dependencies/integration: build system must generate `PERFETTO_VERSION_STRING()` / `PERFETTO_VERSION_SCM_REVISION()` macros when enabled.
- Risks/study notes: fallback version is `"v0.0"` plus `"unknown"` revision. Uses `new` once and never frees by design.
