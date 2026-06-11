# Research: sources/lttng-ust/m4/ae_in_git_repo.m4

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/m4/ae_in_git_repo.m4`
Purpose: autoconf helper to detect whether the build is happening from a git checkout. It caches `ae_cv_in_git_repo` and treats the presence of `$srcdir/bootstrap` as the indicator, then runs caller-provided actions. Integration role is gating repo-only bootstrap/developer behavior; risk is that the heuristic is intentionally narrow and tied to the `bootstrap` file.
