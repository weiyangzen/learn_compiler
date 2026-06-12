# Research: sources/rust-clippy/.github/ISSUE_TEMPLATE/new_lint.yml

## Purpose
Defines the proposal form for new Clippy lint ideas.

## Important APIs/data structures
Applies label `A-lint`. Required fields ask what the lint does and an example. Optional fields capture advantage, drawbacks, comparison with existing lints, and additional context.

## Control flow
GitHub renders the form, users fill structured proposal sections, and maintainers evaluate usefulness, overlap, and false-positive risk.

## Dependencies
Depends on GitHub issue forms and links to Rust lint listings and a Clippy playground template.

## Integration points
Feeds Clippy lint design discussions before implementation in `clippy_lints` and documentation.

## Risks
The playground URL and rustc lint link can age. Proposals may understate drawbacks if optional fields are left blank.

## Test/build signals
Signal is successful form rendering and automatic `A-lint` label. Later acceptance is reflected in lint implementation tests and docs.
