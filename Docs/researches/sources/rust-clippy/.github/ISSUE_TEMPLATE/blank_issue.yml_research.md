# Research: sources/rust-clippy/.github/ISSUE_TEMPLATE/blank_issue.yml

## Purpose
Defines GitHub's blank issue form for Clippy, used when a report does not fit specialized templates.

## Important APIs/data structures
The YAML form has a markdown greeting, required `problem` textarea, optional `version` textarea rendered as text, and `labels` textarea showing `@rustbot label` examples.

## Control flow
GitHub renders the form when users select "Blank Issue"; submitted values become issue body sections.

## Dependencies
Depends on GitHub issue form schema and rustbot label command conventions.

## Integration points
Feeds general issue triage and lets users request labels manually after submission.

## Risks
Because it is broad, reports may omit reproduction details. Placeholder label suggestions can drift from the repository's current label set.

## Test/build signals
Signals are GitHub form validation for the required description and successful rendering in the issue creation UI.
