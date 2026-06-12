# Research: sources/rust-clippy/util/etc/pre-commit.sh

## Purpose
Git pre-commit helper that updates Clippy lint declarations and formats staged Rust files before commit.

## Important APIs/Data Structures
Shell commands `cargo dev update_lints`, `git add`, `git diff --cached`, `grep`, `cargo dev fmt`, and `paste`.

## Control Flow
The script exits on error, updates lint metadata, stages `clippy_lints/src/lib.rs`, detects staged `.rs` files, runs formatter if any exist, and re-adds those files.

## Dependencies
Depends on POSIX shell, Cargo dev tooling, Git index state, grep, and a Clippy repo checkout.

## Integration Points
Hooks into developer commit workflow to keep generated lint lists and formatting in sync with staged changes.

## Risks
Only restages files that were already staged; missing cargo-dev tooling or unusual filenames could break the script.

## Test/Build Signals
A successful hook exits zero and leaves updated lint metadata plus formatted staged Rust files.
