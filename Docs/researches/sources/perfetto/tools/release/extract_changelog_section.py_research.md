# Research: sources/perfetto/tools/release/extract_changelog_section.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/release/extract_changelog_section.py`
- Purpose: extracts one `vX.Y - YYYY-MM-DD:` section body from `CHANGELOG`, for GitHub release-draft automation.
- Important symbols: `extract()` scans with `target_re` for the requested header and `header_re` for the next section boundary, then trims blank lines.
- Dependencies/integration: default changelog path is repo-root `CHANGELOG`; intended for the stable-tag GitHub Actions workflow.
- Risks/study notes: header format is strict, so any changelog style drift breaks extraction; raises `RuntimeError` when the version is absent rather than returning empty output.
