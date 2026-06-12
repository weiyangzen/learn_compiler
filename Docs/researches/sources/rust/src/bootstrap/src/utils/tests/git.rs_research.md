# Research: sources/rust/src/bootstrap/src/utils/tests/git.rs

## Purpose

This file contains integration-style test helpers for build-helper git freshness logic. It creates small git repositories, makes commits with upstream/merge-bot identities, edits files, and asserts how `check_path_modifications` classifies paths.

## Important APIs and Data Structures

The central helper is `GitCtx`, with methods for repository setup, command execution, file writes, commits, and assertions. `git_test` wraps tests in a temporary git context. The file imports `GitConfig`, `PathFreshness`, and `check_path_modifications` from `build_helper::git`.

## Control Flow

A test creates a temporary repository, configures author metadata, commits baseline and upstream-like changes, applies local modifications, then calls `check_path_modifications` against pathspecs. Assertions compare returned `PathFreshness` variants such as `LastModifiedUpstream`, `HasLocalModifications`, and `MissingUpstream`.

## Dependencies

It depends on the external `git` executable, filesystem writes through `OpenOptions`, `Command`, test tempdirs from the sibling module, `CiEnv`, and build-helper git APIs. The logic assumes git commands are available in the test environment.

## Integration Points

These tests guard the bootstrap/build-helper decision about whether CI artifacts can be downloaded from an upstream commit or must be rebuilt locally. They are tied to stage0 git merge commit identity and path freshness checks used by bootstrap.

## Risks

Tests can be flaky or skipped in environments without git. Since they synthesize upstream commits by author email, changes to bors/merge-bot identity handling must update fixtures. Pathspec behavior, negative pathspecs, and shallow-CI assumptions are easy to regress.

## Test and Build Signals

Signals are passing git freshness tests, exact `PathFreshness` values for modified/unmodified paths, no repository setup failures, and meaningful stderr from failed git commands.
