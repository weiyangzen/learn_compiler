# Research: sources/perfetto/ai/skills/perfetto_workflow_android_heap_dump/BUILD

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/ai/skills/perfetto_workflow_android_heap_dump/BUILD`
- Purpose: Bazel packaging for the `perfetto_workflow_android_heap_dump` AI skill.
- Important configuration: same package-wide license/visibility defaults and same validation-test pattern.
- Dependencies: `perfetto_agent_skill`, `perfetto_validate_skill_test`, and globbed content rooted at `SKILL.md`.
- Integration role: integrates AI workflow documentation/assets/scripts into the build graph without exposing implementation details here.
- Risks: same as the other skill BUILDs: effective behavior depends on `PERFETTO_CONFIG.rule_overrides`.
- Study notes: the consistency across all three skill BUILDs suggests `rules.bzl` is the real abstraction point.
