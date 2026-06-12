# Research: sources/rustfmt/build.rs

## Purpose

This build script writes rustfmt commit/channel metadata into Cargo's output directory.

## Important APIs and Data Structures

Important APIs are `env::var_os("OUT_DIR")`, `println!("cargo:rerun-if-...")`, `File::create`, `commit_info`, `channel`, `commit_hash`, `commit_date`, and `Command::new("git")`.

## Control Flow

`main` declares rebuild triggers for `.git/HEAD` and `CFG_RELEASE_CHANNEL`, computes an output path, and writes `commit-info.txt`. `commit_info` best-effort combines channel, short commit hash, and commit date, or returns an empty string if git data is unavailable.

## Dependencies

It depends on Cargo build-script conventions, filesystem access to `OUT_DIR`, optional git availability, and the `CFG_RELEASE_CHANNEL` environment variable.

## Integration Points

It integrates with rustfmt binary version reporting by making commit information available at compile time.

## Risks

Risks include false rebuilds when `.git/HEAD` changes, empty metadata in non-git builds, and assuming git output is valid UTF-8.

## Test and Build Signals

Signals are Cargo rerun lines in build output and a generated `commit-info.txt` under `OUT_DIR`.
