# Research: sources/rust/src/tools/clippy/.github/ISSUE_TEMPLATE/blank_issue.yml

## Purpose

This GitHub issue form provides a generic fallback for Clippy issues that do not match specialized templates. It gathers a free-form description, optional `rustc -Vv` version data, and optional label commands.

## Important APIs and Data Structures

The YAML uses GitHub issue form keys: `name`, `description`, and `body`. Body items include markdown guidance, required `problem` textarea, `version` textarea with text rendering, and `labels` textarea with rustbot label hints.

## Control Flow

When a user chooses "Blank Issue", GitHub renders the configured form. Required validation applies only to the description, while version and label fields remain optional.

## Dependencies

The file depends on GitHub issue forms syntax and downstream rustbot label commands entered by maintainers or users.

## Integration Points

It integrates with Clippy issue triage by keeping open-ended reports structured enough to include reproduction details and version metadata. `config.yml` enables blank issues globally, so this template is available alongside specialized forms.

## Risks

The generic form may collect less precise reproductions than targeted templates. Label suggestions are informational and depend on users formatting rustbot commands correctly.

## Test and Build Signals

Signals include GitHub accepting the issue form schema, the required description validation working, and submitted blank issues containing enough context for triage.
