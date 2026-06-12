# Research: sources/rust/src/tools/clippy/.github/ISSUE_TEMPLATE/false_negative.yml

## Purpose

This issue form captures cases where a Clippy lint should warn but does not. It labels issues as `C-bug` and `I-false-negative`.

## Important APIs and Data Structures

The form contains markdown, required `problem`, optional `lint-name`, `reproducer`, and `version` fields. The reproducer asks for attempted code, expected behavior, and actual behavior.

## Control Flow

GitHub renders the form, requires a summary, and creates a labeled issue. Maintainers can use the lint name and reproducer to identify missing coverage or logic gaps in an existing lint.

## Dependencies

The template depends on GitHub issue form syntax, Clippy label conventions, and users knowing or discovering the relevant lint name.

## Integration Points

False-negative reports feed lint improvement work, test-case additions, and regression tracking. The form complements false-positive reports by separating missing warnings from incorrect warnings.

## Risks

The lint-name field is not required, so triage may need to infer the lint. Incomplete expected/actual descriptions can make it hard to distinguish intentional lint scope from a bug.

## Test and Build Signals

Signals include correct automatic labels, valid issue-form rendering, required summary validation, and filed reports that can be converted into UI tests.
