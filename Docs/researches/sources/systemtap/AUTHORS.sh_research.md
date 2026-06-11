# Research: sources/systemtap/AUTHORS.sh

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/systemtap/AUTHORS.sh`
- Purpose: maintenance script to regenerate an `AUTHORS` file from Git history.
- Important symbols/configuration: `git shortlog -s ${1-}` followed by `cut -b8-` to strip commit counts; comments describe optional commit-range usage.
- Dependencies/integration: relies on `.mailmap` canonicalization in Git.
- Risks/study notes: output formatting depends on `git shortlog` spacing staying compatible with `cut -b8-`, which is brittle.
