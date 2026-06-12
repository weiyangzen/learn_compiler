# Research: sources/rust-clippy/.github/ISSUE_TEMPLATE/false_negative.yml

## Purpose
Defines a specialized bug form for Clippy lints that failed to emit an expected warning.

## Important APIs/data structures
Applies labels `C-bug` and `I-false-negative`. Fields collect required summary, lint name, reproducer with expected versus actual behavior, and rustc version.

## Control flow
GitHub renders the form and applies labels automatically; submitted text gives lint maintainers a missing-warning testcase.

## Dependencies
Depends on GitHub issue forms and Clippy's false-negative triage label.

## Integration points
Connects user reports directly to lint precision work and test additions.

## Risks
The lint name is not required, so triage may need to infer it. Users may report behavior controlled by configuration or MSRV without including that context.

## Test/build signals
Signals are successful issue form rendering and automatic labels on submitted false-negative reports.
