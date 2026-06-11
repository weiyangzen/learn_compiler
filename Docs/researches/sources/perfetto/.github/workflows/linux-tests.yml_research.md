# Research: sources/perfetto/.github/workflows/linux-tests.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/linux-tests.yml`
- Purpose: main reusable Linux CI matrix covering debug/release and sanitizer/compiler variants.
- Key symbols/deps: matrix defines GN args and install-build-deps flags; steps run GN/Ninja, unit/integration tests, diff tests, optional Python tests, optional functional benchmarks, artifact upload, and cache save.
- Integration/risk/study: this is the broadest validation workflow and drives most native coverage; study the host/target `trace_processor_shell` selection and config-specific test gating, since they encode hard-won build/runtime portability rules.
