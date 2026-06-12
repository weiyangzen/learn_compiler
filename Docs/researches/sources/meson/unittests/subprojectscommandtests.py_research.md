# Research: sources/meson/unittests/subprojectscommandtests.py

## Purpose
This file tests the `meson subprojects` command family. It creates temporary Meson projects, local git repositories, wrap files, and package-cache entries to validate `download`, `update`, `foreach`, and `purge` behavior.

## Important APIs/Data Structures
- `SubprojectsCommandTests(BasePlatformTests)` prepares a temporary project root, source project, `subprojects/` directory, and `subprojects/packagecache/` in `setUp()`.
- `_create_project(path, project_name)` writes a minimal `meson.build`.
- `_git(cmd, workdir)` wraps Meson's `git()` helper and returns stripped output.
- Git helpers create repositories, branches, tags, commits, and query current branch/commit.
- `_wrap_create_git(name, revision='master', depth=None)` writes `[wrap-git]` files.
- `_wrap_create_file(name, tarball='dummy.tar.gz')` writes `[wrap-file]` files and creates package-cache placeholders.
- `_subprojects_cmd(args)` invokes `meson subprojects ...` in the temporary project directory.

## Control Flow
`setUp()` builds an isolated project tree. `test_git_update()` then exercises a long sequence of git wrap scenarios: initial download, switching to a new branch with `update --reset`, pulling new commits, switching from another local branch, stashing staged and untracked local changes, checking out tags and commit IDs in detached mode, replacing a non-git local project only when `--reset` is supplied, and shallow download with `revision=head` and `depth=1`.

`test_foreach()` creates file-backed and git-backed subprojects, plus a git subproject without a wrap, then runs `meson subprojects foreach` with different `--types` filters and parses "Executing command in ..." lines. `test_purge()` creates file and git subprojects, nested wrap redirects, and package cache files, then checks dry-run and confirmed purge deletion lists with and without `--include-cache`.

## Dependencies
The file depends on `subprocess`, `tempfile`, `textwrap`, `os`, `pathlib`, and `typing`. It imports Meson's `version_compare`, `git`, and `search_version` helpers, plus the base platform test harness and helper decorators. It requires a functional git executable and, for `test_foreach()`, an executable named `true`.

## Integration Points
The suite validates the interaction between Meson's subprojects CLI, wrap-file parsing, local package cache management, filesystem deletion, and git repository state. It also tests Meson's compatibility logic for git versions before and after support for `git init --initial-branch`.

## Risks
- Git behavior can vary by version and user/global configuration, so the tests explicitly configure identity and initial branch where possible.
- Stash behavior and untracked file handling are subtle; regressions may either lose local work or block patch application.
- Purge tests parse human-readable "Deleting ..." output, so output format changes can break assertions.
- File and redirect wrap handling involves nested paths where accidental deletion outside the intended subprojects/cache tree would be high risk.

## Test/Build Signals
Passing tests signal that `meson subprojects download/update` can clone and reset git wraps correctly, preserve local changes through stashing when needed, handle branch/tag/commit revisions, reject unsafe non-git updates without `--reset`, filter `foreach` by subproject type, and report/delete purge targets and cache files correctly. Failures usually indicate regressions in subproject CLI orchestration, wrap metadata handling, git command sequencing, or purge safety.
