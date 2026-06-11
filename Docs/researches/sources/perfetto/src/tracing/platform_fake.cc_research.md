# Research: sources/perfetto/src/tracing/platform_fake.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/platform_fake.cc`
- Purpose: fake platform stub for builds that include client-library pieces without a usable runtime platform.
- Important symbols: `Platform::GetDefaultPlatform()` returns `nullptr`.
- Dependencies/integration: only includes public `perfetto/tracing/platform.h`.
- Risks/study notes: any code path assuming a non-null default platform must be guarded in configurations using this file.
