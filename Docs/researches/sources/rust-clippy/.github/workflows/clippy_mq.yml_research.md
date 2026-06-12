# Research: sources/rust-clippy/.github/workflows/clippy_mq.yml

## Purpose
Defines the merge-queue CI suite for Clippy across platforms, metadata collection, and integration tests.

## Important APIs/data structures
Global env disables incremental builds, sets target dir, and denies warnings. Jobs include `base` matrix over Linux, i686 Linux, Windows, and macOS; `metadata_collection`; `integration_build`; `integration` matrix over external crates; and `conclusion`.

## Control flow
Base builds/tests Clippy and subcrates, including `clippy_config`, and runs `.github/driver.sh`. Integration build produces a reusable integration binary artifact, integration jobs download it and run against selected crates. The conclusion job verifies all dependencies.

## Dependencies
Depends on GitHub-hosted runners, rustup, Cargo, platform packages for i686, artifact upload/download actions, and external integration repositories.

## Integration points
This is the broadest pre-merge gate, covering Clippy itself, subcrates, driver behavior, metadata collection, and real-world crate compatibility.

## Risks
Must stay in sync with PR workflow where noted. External integration crates or runner images can introduce unrelated failures. Artifact extraction assumes target directory structure and executable bits.

## Test/build signals
Signals are successful platform matrix builds/tests, subcrate tests, driver tests, metadata collection, integration crate runs, and final `jq` conclusion.
