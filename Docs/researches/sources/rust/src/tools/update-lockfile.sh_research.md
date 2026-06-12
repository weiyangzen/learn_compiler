# Research: sources/rust/src/tools/update-lockfile.sh

Purpose

This shell script updates Cargo lockfiles for Rust's main compiler/tools workspace, the library workspace, and the rustbook tool workspace, capturing update logs for dependency bump review.

Important APIs/Data Structures

- `set -euo pipefail` makes command, unset-variable, and pipeline failures abort the script.
- `cargo update` runs in the current workspace.
- `cargo update --manifest-path library/Cargo.toml` updates the library workspace.
- `cargo update --manifest-path src/tools/rustbook/Cargo.toml` updates rustbook dependencies.
- `cargo_update.log` is the cumulative log file.

Control Flow

The script overwrites `cargo_update.log` with a compiler/tools heading, runs the first update while filtering out the standard crates.io index line, appends library and rustbook headings, and repeats the update-and-tee pattern for those manifests.

Dependencies

It requires Bash, Cargo, network or vendored registry access as configured, and a working checkout layout containing `library/Cargo.toml` and `src/tools/rustbook/Cargo.toml`.

Integration Points

It is used during regular dependency bumps to refresh lockfiles and provide a concise `cargo_update.log` for review. It touches dependency resolution across multiple Rust workspaces.

Risks

Running it can change lockfiles broadly. The sed filter only removes lines containing `crates.io index`, so Cargo output changes can alter logs. Because it updates multiple workspaces in sequence, a later failure leaves earlier lockfile changes present.

Test/Build Signals

Successful completion means all three cargo update invocations exited successfully and `cargo_update.log` contains headings and filtered update output. Follow-up build/test jobs are needed to validate the new dependency graph.
