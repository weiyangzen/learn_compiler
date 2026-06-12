# Research: sources/rust-clippy/.github/ISSUE_TEMPLATE/bug_report.yml

## Purpose
Defines the standard Clippy bug report issue form.

## Important APIs/data structures
Sets default label `C-bug`. Body fields collect required summary, reproducer with Rust code/current output/desired output, rustc version, and additional label commands.

## Control flow
GitHub applies the template and label when selected; required summary validation occurs before issue submission.

## Dependencies
Depends on GitHub issue forms, Clippy label taxonomy, and users providing `rustc -Vv` context.

## Integration points
Routes ordinary behavior bugs into triage with enough reproduction information for lint authors.

## Risks
The reproducer field is not required, so reports can still be incomplete. The version placeholder may become stale but remains illustrative.

## Test/build signals
GitHub UI rendering and automatic `C-bug` label application are the main signals.
