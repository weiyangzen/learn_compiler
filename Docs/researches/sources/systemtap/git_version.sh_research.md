# Research: sources/systemtap/git_version.sh

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/git_version.sh`
Purpose: generate a C header fragment describing git/build provenance, optionally as a full example program. Key configuration is CLI parsing for `--output`, `--srcdir`, `--keep-if-no-repo`, `--example`, plus emitted macros such as `GIT_REPO`, `GIT_SHAID`, `GIT_BRANCH`, `GIT_DIRTY`, `GIT_MESSAGE`. Dependencies are POSIX shell tools, `git`, `sed`, `tr`, `wc`, `cmp`, and `mv`; it integrates into autotools-style builds by producing stable generated output and avoiding rewrites when unchanged. Risks/study notes: remote URL credential stripping relies on a simple regex, dirty detection uses old-git-compatible commands, and the script intentionally supports dist-tarball/non-repo builds.
