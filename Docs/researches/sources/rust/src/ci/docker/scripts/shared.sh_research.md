# Research: sources/rust/src/ci/docker/scripts/shared.sh

## Purpose
This sourced shell library provides common Docker build helpers for hiding noisy output, retrying flaky commands, and downloading verified tar archives.

## Important APIs/Data Structures
Functions are `hide_output`, `retry`, and `download_tar_and_extract_into_dir`. `hide_output` writes command output to `/tmp/build.log` and emits periodic progress messages.

## Control Flow
`hide_output` disables xtrace, installs an ERR trap that prints the log, runs a background heartbeat, executes the command into the log, clears the trap, kills the heartbeat, and restores tracing. `retry` attempts a command up to five times. The downloader loops until a file's SHA-256 matches, then extracts it into the requested directory.

## Dependencies
It depends on Bash, curl, sha256sum, tar, mktemp, and caller discipline because it is meant to be sourced.

## Integration Points
Many Docker scripts source or copy this file for long native builds and verified downloads, especially cross-toolchain builders.

## Risks
The heartbeat process cleanup can leak if commands terminate unexpectedly outside the handled ERR path. `mktemp -u` in the downloader has a race-prone filename pattern.

## Test/Build Signals
Signals are cleaner CI logs during successful builds and full `/tmp/build.log` output on failure, plus hash-verified extracted archives.
