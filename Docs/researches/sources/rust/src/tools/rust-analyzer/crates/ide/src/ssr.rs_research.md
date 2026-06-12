# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/ssr.rs

## Purpose

This file bridges structural search and replace (SSR) into the IDE assists system. It exists in `ide` so SSR assists can depend on `ide_ssr` without forcing the general assists crate to do so.

## Important APIs/data structures

- `ssr_assists(db, resolve, frange)` returns zero or two `Assist` values.
- `ide_ssr::ssr_from_comment` parses an SSR rule from the selected file range and returns a match finder plus the source comment range.
- `AssistResolveStrategy` controls whether edits are computed immediately.
- `SourceChange::from_text_edit` is used for file-local edits; `SourceChange::from_iter` is used for workspace-wide edits.

## Control flow

The function starts with capacity for two assists, asks SSR to parse the selected comment, and returns an empty list if the comment is not an SSR rule. When resolution is requested, it computes edits once from the match finder, builds one source change limited to the current file, and one source change over all matched files. It then constructs two grouped assists, "Apply SSR in file" and "Apply SSR in workspace", both targeting the SSR comment range.

## Dependencies

The file imports assist types from `ide_assists`, database and range types from `ide_db`, labels/source changes, and `ide_ssr`. Its test module additionally uses fixture databases, local-root setup, and `expect_test`.

## Integration points

The assists are grouped under `GroupLabel("Apply SSR")` and use `AssistId::refactor_rewrite("ssr")`, making them visible as refactoring actions. The resolve strategy allows clients to request lightweight unresolved assists first and resolve edits lazily later.

## Risks

Workspace-wide edits can span many files, so eager resolution may be expensive. The file-local source change defaults to an empty edit if no current-file match exists, which is useful for a stable assist but requires clients to handle no-op changes. Correct behavior depends on SSR comment parsing and match-finder edit generation outside this file.

## Test/build signals

The in-file tests cover non-SSR comments, resolved assists with file and workspace edits, and unresolved assists with `source_change: None`. The test setup marks workspace roots so workspace SSR behavior includes the secondary file.
