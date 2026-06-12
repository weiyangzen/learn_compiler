# Research: sources/nasm/tools/tag-release

## Purpose
Shell helper for tagging a NASM release version and optionally pushing the branch and tags to a remote repository.

## Important APIs/Data Structures
CLI accepts --ver=, --repo=, --branch=, --push, --no-push, or a bare version. Variables include version, repo, branch, push, and tag.

## Control Flow
Parses options, validates version, writes version file, commits it, creates annotated tag nasm-version, and if requested pushes branch, tag, and all tags.

## Dependencies
Depends on /bin/sh, sed, git, and write access to the repository/remotes.

## Integration Points
Maintainer workflow for release version commits and tag publication.

## Risks
It modifies version, creates commits/tags, and can push to remotes. Missing repo/branch with --push may invoke unintended git defaults.

## Test/Build Signals
Success is git commit/tag creation and optional push command success.
