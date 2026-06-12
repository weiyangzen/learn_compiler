# Research: sources/rust/src/tools/clippy/.github/ISSUE_TEMPLATE/false_positive.yml

## Purpose

This issue form captures Clippy warnings that users believe are incorrect. It applies `C-bug` and `I-false-positive` labels and asks for the lint name, reproducer, output, version, and optional labels.

## Important APIs and Data Structures

GitHub form fields include required `problem`, optional `lint-name`, `reproducer`, `version`, and `labels`. The reproducer template prompts for code, observed Clippy output, and expected behavior.

## Control Flow

Users select the false-positive template, fill the structured fields, and GitHub creates a labeled issue. The Clippy team can turn the reproducer into a UI test or adjust lint applicability.

## Dependencies

The file depends on GitHub issue forms, Clippy issue labels, rustbot label commands, and `rustc -Vv` version output conventions.

## Integration Points

False-positive reports are key inputs for lint precision, suggestion applicability, and regression prevention. The labels help triage separate these from ordinary bugs.

## Risks

The form permits missing lint names or output, which can slow diagnosis. The additional-label command text is advisory and not validated by GitHub.

## Test and Build Signals

Signals include schema acceptance by GitHub, automatic labeling, usable code/output fields in filed issues, and later UI tests reproducing reported false positives.
