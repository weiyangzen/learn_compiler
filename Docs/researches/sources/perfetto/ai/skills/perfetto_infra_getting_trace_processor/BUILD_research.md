# Research: sources/perfetto/ai/skills/perfetto_infra_getting_trace_processor/BUILD

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/ai/skills/perfetto_infra_getting_trace_processor/BUILD`
- Purpose: Bazel packaging for one AI skill named `perfetto_infra_getting_trace_processor`.
- Important configuration: public package visibility and default license come from `@perfetto_cfg//:perfetto_cfg.bzl`; defines both a validation test and a skill target.
- Dependencies: loads `perfetto_agent_skill` and `perfetto_validate_skill_test` from `@perfetto//bazel:rules.bzl`; packages `SKILL.md`, `references/**`, `assets/**`, and optional `scripts/**`.
- Integration role: exposes skill content as a build target in environments where `agent_skill` is overridden to a real implementation.
- Risks: in standalone Bazel, `perfetto_agent_skill` is a noop by default, so presence of the target may depend on embedder overrides; validation semantics are not visible here.
- Study notes: this BUILD file is purely metadata; the actual skill content is intentionally outside the provided subset.
