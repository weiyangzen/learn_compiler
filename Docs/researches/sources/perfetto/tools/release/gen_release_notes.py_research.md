# Research: sources/perfetto/tools/release/gen_release_notes.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/release/gen_release_notes.py`
- Purpose: semi-automates release comms by collecting commits since a tag and generating AI prompts for changelog updates and release notes.
- Important symbols/config: `get_git_commits_since_tag()` auto-detects latest `v*.*` tag via `git tag --sort=-version:refname`; `detect_current_version()` prefers exact-match tag on `HEAD`; prompt generators embed detailed instructions and GitHub URLs.
- Dependencies/integration: assumes a git checkout, interactive user, writable output dir, and an external AI/editor workflow to update `CHANGELOG`.
- Risks/study notes: not a full release generator, only a prompt scaffolder; exits if no commits exist since tag; prompt text bakes style guidance that may drift from actual project conventions.
