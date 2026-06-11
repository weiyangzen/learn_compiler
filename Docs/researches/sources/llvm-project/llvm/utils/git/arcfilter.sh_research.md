# Research: sources/llvm-project/llvm/utils/git/arcfilter.sh

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/git/arcfilter.sh`
Purpose: Rewrites the HEAD commit message to strip Phabricator-era metadata (`Reviewers`, `Subscribers`, `Differential Revision`, etc.) before amending. Important integration is the `git log | sed | awk | git commit --amend -F -` pipeline. Risks: this is destructive history editing, assumes a specific commit-message template, and has no dry-run or backup path.
