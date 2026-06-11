# Research: sources/lttng-tools/src/vendor/REUSE.toml

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/vendor/REUSE.toml`
- Purpose: REUSE license metadata for vendored third-party code.
- Key symbols/config: aggregate annotations for `fmt/**`, `msgpack/**`, `optional.hpp` with SPDX copyright/license tags.
- Dependencies/integration: compliance/build-distribution metadata, not runtime logic.
- Risks/study notes: coverage is selective; only listed vendor paths are annotated here, so license audits should verify remaining vendored files separately.
