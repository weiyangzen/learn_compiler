# Research: sources/llvm-project/llvm/utils/git/github-automation.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/git/github-automation.py`
Purpose: Large multi-command GitHub automation entrypoint covering subscriber notifications, newcomer guidance, commit-request summaries, release-branch cherry-pick automation, llvmbot git config, and release-note prompting. Important classes/functions include `IssueSubscriber`, `PRSubscriber`, `PRGreeter`, `CommitRequestGreeter`, `PRBuildbotInformation`, `ReleaseWorkflow`, `setup_llvmbot_git`, and `request_release_note`; dependencies span PyGithub, GitPython, `requests`, GraphQL, and local git state. Risks are substantial: many commands mutate GitHub issues/PRs/labels/branches, the release workflow assumes milestone descriptions encode `branch: ...`, and exception handling is broad around high-impact operations.
