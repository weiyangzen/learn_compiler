# Research: sources/perfetto/src/base/virtual_destructors.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/virtual_destructors.cc`
- Purpose: central translation unit defining out-of-line virtual destructor(s) for interface types to satisfy `-Wweak-vtables`.
- Important symbols/config: currently only `TaskRunner::~TaskRunner() = default;`.
- Dependencies/integration: pairs with `perfetto/base/task_runner.h`; reduces need for one `.cc` per abstract interface.
- Risks/study notes: low logic content; ABI-relevant because it anchors vtable emission for the current build target.
