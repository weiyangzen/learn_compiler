# Research: sources/rust/src/build_helper/src/git.rs

## Purpose

This module centralizes git command helpers used by bootstrap to classify local path modifications, find upstream merge commits, and list modified or untracked files.

## Important APIs and Data Structures

Key types are `GitConfig` and `PathFreshness`. Public APIs include `output_result`, `check_path_modifications`, `changes_since`, `get_closest_upstream_commit`, `get_git_modified_files`, and `get_git_untracked_files`. Important internals include `get_latest_upstream_commit_that_modified_files`, `resolve_commit_sha`, `run_git_diff_index`, `escape_email_git_regex`, and the temporary bors email constant.

## Control Flow

Freshness checks assert relative pathspecs, choose an upstream SHA differently for GitHub Actions versus local histories, compute changed paths with `git diff-index`, and return whether artifacts can use upstream output or require local rebuilds. Other helpers resolve the closest upstream merge commit by author email, refresh the index before diffing, filter deleted files and extensions, and list untracked files.

## Dependencies

It depends on the external `git` executable, pathspec semantics, `CiEnv`, stage0-provided merge commit email/nightly branch configuration, process `Command`, stdout UTF-8, and git history shape for bors/automation commits.

## Integration Points

Bootstrap uses this module to avoid rebuilding or redownloading artifacts unnecessarily and to detect locally modified files. Tests under bootstrap utils synthesize repositories for these paths. The temporary bors email bridges a known migration window.

## Risks

History-shape assumptions are critical: shallow CI, PR merge commits, try/auto merges, subtree sync branches, and author-email changes can all change results. Negative pathspecs and extension filtering need careful handling. The FIXME temporary email should be removed on schedule to avoid stale matching.

## Test and Build Signals

Signals are passing git helper tests, correct behavior in local and GitHub Actions clones, reliable output when no upstream commit exists, and no spurious artifact rebuild/download decisions after rebases or subtree syncs.
