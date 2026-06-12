# Research: sources/rust-clippy/tests/ui/update-all-references.sh

## Purpose

This helper script fixture documents that the historical reference-update script has been replaced by `cargo bless`; its behavior is a simple shell message rather than test logic.

## Important APIs/Data Structures

The script has no Rust API surface. Its only executable behavior is a Bash shebang followed by `echo "Please use 'cargo bless' instead."`, making the shell command itself the relevant interface.

## Control Flow

Execution is linear: the shell starts, prints the replacement instruction, and exits with the status of `echo`. There are no branches, arguments, filesystem writes, or subprocesses.

## Dependencies

The only runtime dependency is `/bin/bash`; the message names `cargo bless` as the intended external workflow but does not invoke it.

## Integration Points

The file integrates with the UI test directory as a compatibility stub for developers looking for the old reference-update helper. It points maintainers toward the standard blessing workflow without mutating references itself.

## Risks

Risk is minimal, but tooling that expects this script to update files will silently do nothing beyond printing guidance. Any future change should preserve the no-write behavior unless the test workflow intentionally changes.

## Test/Build Signals

Build signal is shell syntax validity. Test signal is that invoking the script prints the cargo-bless guidance and returns successfully.
