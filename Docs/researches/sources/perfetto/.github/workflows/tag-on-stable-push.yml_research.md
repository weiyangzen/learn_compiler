# Research: sources/perfetto/.github/workflows/tag-on-stable-push.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/tag-on-stable-push.yml`
- Purpose: automatic workflow triggered by pushes to `stable` that creates the release tag and draft GitHub release if missing.
- Key symbols/deps: derives version via `tools/write_version_header.py --stdout --no_git`, skips if tag exists, pushes annotated tag with GitHub App token, extracts release notes from changelog via `tools/release/extract_changelog_section.py`, creates draft release with `gh`.
- Integration/risk/study: this is the bridge from branch promotion to published release metadata; idempotency comes from the explicit tag existence check and “release exists” short-circuit.
