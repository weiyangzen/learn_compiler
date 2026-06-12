# Research: sources/rust/src/tools/lint-docs/src/groups.rs

## Purpose

Generates the lint group documentation table for the rustc book from `rustc -Whelp` output.

## Important APIs/Data Structures

`GROUP_DESCRIPTIONS` maps known lint groups to prose. `LintGroups` is a sorted map from group name to lint names. Methods on `LintExtractor` include `generate_group_docs`, `collect_groups`, and `make_groups_table`.

## Control Flow

`generate_group_docs` reads `groups.md`, replaces `{{groups-table}}`, and writes it back. `collect_groups` runs rustc `-Whelp` and parses the groups section. `make_groups_table` validates group descriptions, links group member lints to generated listing pages, and warns or errors depending on `validate`.

## Dependencies

Depends on `rustc_path`, filesystem APIs, `Command`, sorted collections, and `Lint` definitions from the library module.

## Integration Points

Called by `LintExtractor::extract_lint_docs` after lint pages are generated, so group links can point to known lint definitions.

## Risks

`rustc -Whelp` output parsing is format-sensitive. Missing group descriptions or missing lint docs become hard errors only in validation mode.

## Test/Build Signals

Signals include parse failures on `-Whelp`, missing group descriptions, missing lint definitions, and generated `groups.md` table content.
