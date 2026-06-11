# Research: sources/perfetto/.github/workflows/update-codeowners.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/update-codeowners.yml`
- Purpose: scheduled/manual automation regenerating `.github/CODEOWNERS` from distributed ownership files and opening a PR when it changes.
- Key symbols/deps: checks out `main`, sets up Python, runs `python3 tools/gen_github_codeowners`, diffs `.github/CODEOWNERS`, uses `peter-evans/create-pull-request`.
- Integration/risk/study: deliberately runs on `main` to avoid executing modified scripts from PR branches, which is a good security pattern for automation workflows.
