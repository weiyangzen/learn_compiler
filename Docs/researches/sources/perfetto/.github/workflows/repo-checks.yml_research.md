# Research: sources/perfetto/.github/workflows/repo-checks.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/repo-checks.yml`
- Purpose: reusable non-platform-specific validation workflow for presubmit logic, generated artifacts, SDK amalgamation, and docs.
- Key symbols/deps: fetches merge parents, optionally fetches upstream base, installs deps with `--ui`, runs `tools/run_presubmit`, `tools/gen_all --check-only`, `tools/test_gen_amalgamated.py`, and `infra/perfetto.dev/build`.
- Integration/risk/study: this is the repo hygiene layer complementing compile/test workflows; it depends heavily on helper scripts outside the manifest, so follow those scripts next when studying policy or generation rules.
