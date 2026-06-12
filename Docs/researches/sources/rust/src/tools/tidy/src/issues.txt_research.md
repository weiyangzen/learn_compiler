# Research: sources/rust/src/tools/tidy/src/issues.txt

## Purpose

`issues.txt` is the allow-list of legacy UI test files whose names are issue-number-only forms such as `issue-12345.rs`. Tidy uses it to prevent new non-descriptive issue-only test names while allowing existing cases until they are renamed or removed.

## Important APIs and Data Structures

The file is plain text consumed by `include_str!("issues.txt")` in `ui_tests.rs`. It starts with a fixed warning header and then sorted path entries relative to `tests/`, mostly under `ui` and `ui-fulldeps`.

## Control Flow

There is no executable control flow in this file. At compile time, tidy embeds the text. At runtime, `ui_tests::check` strips the fixed header, checks that entries are sorted, treats the remaining lines as a `BTreeSet`, removes entries as matching files are seen, and reports stale entries that no longer exist.

## Dependencies

The file depends on exact header text expected by `ui_tests.rs` and on paths matching the repository's test layout. It also depends on `x test tidy --bless` as the supported update path.

## Integration Points

It integrates directly with `deny_new_nondescriptive_test_names` in `ui_tests.rs`. When `--bless` is enabled, tidy can rewrite this file to remove stale entries and restore sorted order.

## Risks

Manual edits are risky because unsorted entries fail tidy and missing/extra entries change which issue-only filenames are permitted. The warning header is part of the parser contract; changing it without updating `ui_tests.rs` breaks `strip_prefix(...).unwrap()`.

## Test and Build Signals

`x test tidy` reports unsorted allow-list entries, stale paths, or new issue-only UI test names absent from the list. `x test tidy --bless` is the intended cleanup signal for stale entries.
