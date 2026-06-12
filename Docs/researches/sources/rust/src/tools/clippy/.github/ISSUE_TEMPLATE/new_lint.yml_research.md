# Research: sources/rust/src/tools/clippy/.github/ISSUE_TEMPLATE/new_lint.yml

## Purpose

This issue form collects proposals for new Clippy lints. It applies the `A-lint` label and asks users to describe behavior, advantage, drawbacks, examples, and comparison with existing lints.

## Important APIs and Data Structures

The form uses fields `what`, `advantage`, `drawbacks`, `example`, `comparison`, and `context`. Required validation applies to the "What it does" and example fields.

## Control Flow

GitHub renders the template and creates a labeled issue after required fields are supplied. The comparison field links to a Clippy playground preset and rustc allowed-by-default lint documentation to reduce duplicate proposals.

## Dependencies

The template depends on GitHub issue forms, Clippy labels, the Rust playground, and rustc lint documentation URLs.

## Integration Points

Lint proposals enter Clippy design triage through this form. The resulting issue can guide implementation with `cargo dev new_lint`, tests, documentation, and category selection.

## Risks

Links and lint category guidance can become stale. If users skip drawbacks or comparison detail, maintainers may need extra discussion before deciding whether a lint belongs in Clippy.

## Test and Build Signals

Signals include valid GitHub form rendering, automatic `A-lint` labeling, enforced required proposal fields, and issues that contain enough detail to evaluate lint scope and utility.
