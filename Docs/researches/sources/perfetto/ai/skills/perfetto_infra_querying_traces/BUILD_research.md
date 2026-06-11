# Research: sources/perfetto/ai/skills/perfetto_infra_querying_traces/BUILD

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/ai/skills/perfetto_infra_querying_traces/BUILD`
- Purpose: identical packaging pattern for the `perfetto_infra_querying_traces` AI skill.
- Important configuration: same public visibility and license wiring via `PERFETTO_CONFIG`.
- Dependencies: same macro pair from `@perfetto//bazel:rules.bzl`; collects `SKILL.md`, `references/**`, `assets/**`, `scripts/**`.
- Integration role: registers another skill unit for internal/extended Bazel environments that support skill targets.
- Risks: same noop-by-default behavior in standalone builds; any missing referenced assets/scripts would affect packaging, but file existence is not visible here.
- Study notes: compare with the other skill BUILDs to see a standardized contract for skill bundles.
