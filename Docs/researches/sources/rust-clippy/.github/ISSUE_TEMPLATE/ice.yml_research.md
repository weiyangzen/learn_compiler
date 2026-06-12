# Research: sources/rust-clippy/.github/ISSUE_TEMPLATE/ice.yml

## Purpose
Defines the issue form for internal compiler errors triggered while running Clippy.

## Important APIs/data structures
Applies labels `C-bug` and `I-ICE`. Fields collect required summary, rustc version, and backtrace/error output in a collapsible details block.

## Control flow
Users select the ICE form, provide a minimized or crate-level reproducer, and include backtrace output from `RUST_BACKTRACE=1 cargo clippy`.

## Dependencies
Depends on GitHub issue forms and the referenced minimization guidance link.

## Integration points
Routes crash reports into high-priority compiler or Clippy triage where backtraces and versions are essential.

## Risks
No required field enforces an actual backtrace or reproducible crate. The minimization link is external and can drift.

## Test/build signals
Signal is GitHub UI rendering and automatic ICE labeling; technical validation occurs later by reproducing the crash in tests.
