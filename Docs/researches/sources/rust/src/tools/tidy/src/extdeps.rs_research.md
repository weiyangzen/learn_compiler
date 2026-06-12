# Research: sources/rust/src/tools/tidy/src/extdeps.rs

## Purpose

This tidy check scans workspace `Cargo.lock` files for package sources and allows only vendorable registry sources plus a specific approved git source.

## Important APIs and Data Structures

Important data are `ALLOWED_SOURCES` and `check`. The check reuses `deps::WORKSPACES` and `deps::has_missing_submodule`.

## Control Flow

`check` iterates all configured workspaces, skips missing submodules outside CI, requires each `Cargo.lock`, reads it line by line, extracts `source = ...` values, and reports any source not present in the allowed list.

## Dependencies

Dependencies are filesystem reads, tidy diagnostics, and dependency workspace metadata from `deps.rs`. It uses line-based lockfile scanning rather than a TOML parser.

## Integration Points

It integrates with dependency policy by ensuring locked packages come from sources that Rust can vendor or has explicitly approved.

## Risks

Risks include line-format assumptions in Cargo.lock, stale approved git revisions, and duplicated missing-lockfile reporting with `deps.rs`. New legitimate sources require explicit policy updates.

## Test and Build Signals

Signals are tidy errors such as `invalid source: ...` or missing workspace lockfile diagnostics. Successful tidy means all scanned lockfile sources match the allowlist.
