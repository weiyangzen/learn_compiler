# Research: sources/rust/.github/ISSUE_TEMPLATE/config.yml

## Purpose
GitHub issue template configuration for rust-lang/rust.

## Important APIs/Data Structures
Enables blank issues and defines contact links for general questions, language feature requests, and Clippy bugs.

## Control Flow
When a user opens an issue, GitHub offers these links alongside templates and routes some reports to external forums or the Clippy repo.

## Dependencies
Depends on GitHub issue template config schema and URLs for Rust forums, internals, and rust-clippy issues.

## Integration Points
Guides issue triage by steering non-rustc reports to the right venue.

## Risks
Wrong URLs or descriptions can misroute users and increase triage load.

## Test/Build Signals
GitHub new-issue UI should render the configured contact links.
