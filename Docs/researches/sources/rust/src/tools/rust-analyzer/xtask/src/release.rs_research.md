# Research: sources/rust/src/tools/rust-analyzer/xtask/src/release.rs

## Purpose

Implements the rust-analyzer xtask command that prepares a new changelog post for a release. It updates release branch state, reads website posts, determines the next changelog number, and writes a generated AsciiDoc changelog.

## Important APIs and Data Structures

The public surface is `flags::Release::run`. Important values are the `website_root`, `changelog_dir`, current ISO date, current git commit hash, previous release tag, and computed `changelog_n`.

## Control Flow

In non-dry-run mode it switches to the `release` branch, fetches tags, resets to `tags/nightly`, and force-pushes. It then switches the website checkout to `src`, pulls it, computes the next changelog number from post filenames, finds the latest release tag, calls `changelog::get_changelog`, and writes the new dated `.adoc` file.

## Dependencies

Depends on `xshell` command execution, helpers from the xtask crate (`date_iso`, `is_release_tag`, `project_root`), Git command-line behavior, and the sibling `release::changelog` module.

## Integration Points

It connects the rust-analyzer repository with a sibling `rust-analyzer.github.io` checkout. The generated file is later consumed by the website and by the publish flow that converts changelog posts to GitHub release notes.

## Risks

The main risks are destructive branch operations in non-dry-run mode, reliance on a sibling website checkout, floating-point parsing of changelog suffixes, and `unwrap` on finding a previous release tag.

## Test and Build Signals

Signals include using `dry_run` for changelog generation, checking git branch/tag state manually, and validating the generated AsciiDoc through the publish-note converter tests before publication.
