# Research: sources/rust-clippy/.github/ISSUE_TEMPLATE/config.yml

## Purpose
Configures GitHub issue template behavior for Clippy.

## Important APIs/data structures
Enables blank issues and adds a contact link to the Rust Programming Language Forum.

## Control flow
GitHub reads this file when rendering the new issue chooser and shows the forum link alongside issue forms.

## Dependencies
Depends on GitHub issue template configuration schema and the external forum URL.

## Integration points
Steers general Rust questions away from the Clippy issue tracker while still allowing blank issues.

## Risks
If the forum URL or GitHub schema changes, the contact link can become ineffective. Blank issues remain enabled, so non-actionable reports can still be filed.

## Test/build signals
Signal is the issue chooser showing blank issue support and the forum contact link.
