# Research: sources/rustup/.github/ISSUE_TEMPLATE/bug_report.yml

## Purpose

This GitHub issue form defines the standard rustup bug-report workflow and required diagnostic fields.

## Important APIs and Data Structures

Important fields include top-level `name`, `description`, `labels: [bug]`, and a `body` list with markdown, required verification checkboxes, textareas for problem and steps, optional solution/notes, and required console-rendered rustup version, toolchains, and OS version fields.

## Control Flow

GitHub renders the YAML form when a user selects the bug report template. Required controls block submission until verification, problem, reproduction steps, version, toolchain, and OS fields are filled.

## Dependencies

It depends on GitHub issue forms YAML schema and rustup support expectations such as `rustup --version` and `rustup show` output.

## Integration Points

The template integrates with GitHub Issues and triage labels, ensuring reports arrive with the `bug` label and enough environment data for maintainers.

## Risks

Risks include requiring users to assert they are on the latest rustup version, which may be hard for broken installations, and stale links to tags/issues.

## Test and Build Signals

Signals are GitHub issue-form validation, the applied `bug` label, and consistently populated diagnostic sections in submitted issues.
