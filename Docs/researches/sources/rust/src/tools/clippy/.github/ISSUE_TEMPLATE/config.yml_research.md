# Research: sources/rust/src/tools/clippy/.github/ISSUE_TEMPLATE/config.yml

## Purpose

This file configures Clippy's GitHub issue template picker. It enables blank issues and provides a contact link for general Rust questions.

## Important APIs and Data Structures

The keys are `blank_issues_enabled` and `contact_links`. The single contact link points to the Rust Programming Language Forum with explanatory text.

## Control Flow

When users open a new issue, GitHub reads this configuration to decide whether blank issues are allowed and which non-issue contact links appear in the chooser.

## Dependencies

The file depends on GitHub repository issue template configuration semantics. The contact target depends on `https://users.rust-lang.org`.

## Integration Points

It integrates with all sibling issue templates by governing issue chooser behavior. The forum link diverts support questions away from the Clippy issue tracker.

## Risks

Allowing blank issues can admit vague reports, but disabling them could block unusual valid reports. If the forum URL or wording becomes stale, users may be misdirected.

## Test and Build Signals

Signals include GitHub showing the blank issue option and the Rust forum contact link in the issue chooser without YAML schema errors.
