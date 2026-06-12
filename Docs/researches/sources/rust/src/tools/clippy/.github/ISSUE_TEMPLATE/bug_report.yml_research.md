# Research: sources/rust/src/tools/clippy/.github/ISSUE_TEMPLATE/bug_report.yml

## Purpose

This issue form captures general Clippy bug reports. It applies the `C-bug` label and asks for a summary, reproducer, compiler version, and optional additional labels.

## Important APIs and Data Structures

The form uses GitHub issue form fields with `problem`, `reproducer`, `version`, and `labels` identifiers. The reproducer textarea pre-populates sections for Rust code, current output, and desired output.

## Control Flow

GitHub renders the form when selected, enforces the summary as required, and creates an issue with the configured label and submitted field values. The user can optionally include rustbot label commands in the labels field.

## Dependencies

The template depends on GitHub issue form support and Clippy triage conventions for `C-bug` and rustbot labels. Version collection assumes `rustc -Vv` output.

## Integration Points

It routes broad behavioral bugs into Clippy's issue tracker and complements more specific false-positive, false-negative, ICE, and new-lint forms.

## Risks

The reproducer field is optional, so low-quality reports can still be filed. Placeholder code/output must stay current enough to guide users toward actionable examples.

## Test and Build Signals

Signals include valid GitHub YAML parsing, automatic `C-bug` labeling, required summary enforcement, and reports that contain enough reproduction and version data for maintainers.
