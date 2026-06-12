# Research: sources/rust/src/build_helper/src/stage0_parser.rs

## Purpose

This module parses Rust's checked-in `stage0` configuration into structured metadata for bootstrap compiler, optional rustfmt, distribution servers, checksums, and git upstream settings.

## Important APIs and Data Structures

Public structures are `Stage0`, `VersionMetadata`, and `Stage0Config`. The public parser is `parse_stage0_file`, which uses `include_str!("../../stage0")` and fills fields such as compiler/rustfmt version, channel manifest hash, git commit hash, date, servers, `git_merge_commit_email`, `nightly_branch`, and `checksums_sha256`.

## Control Flow

The parser iterates trimmed lines, skips blanks and comments, splits `key=value`, matches known keys into config/compiler/rustfmt fields, stores keys beginning with `dist` as SHA-256 checksums, and prints a message for unsupported fields.

## Dependencies

It depends on the repository `src/stage0` file layout and `BTreeMap` for deterministic checksum storage. It does not use a general TOML/parser format; the stage0 file is a simple key-value contract.

## Integration Points

Bootstrap and build-helper git logic consume this metadata for stage0 download locations, tool versions, checksums, and upstream merge commit detection.

## Risks

Any new stage0 key must be added here or it will be ignored with only a print. `split_once('=').unwrap()` assumes every non-comment line is valid. The `dist*` checksum catch-all may capture unintended keys if naming changes.

## Test and Build Signals

Signals are successful bootstrap startup, parsed stage0 fields matching the checked-in file, correct stage0 downloads/checksums, and no unsupported-field messages for expected keys.
