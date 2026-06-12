# Research: sources/rust/src/tools/compiletest/src/directives/line.rs

## Purpose

`line.rs` parses one source line into a `DirectiveLine` when it begins with the compiletest directive prefix `//@`.

## Important APIs and Data Structures

- `line_directive()` returns `Option<DirectiveLine<'a>>`.
- `DirectiveLine` stores file path, line number, optional revision, raw directive text, and directive name.
- Methods include `applies_to_test_revision()`, `value_after_colon()`, `remark_after_space()`, and `display()`.

## Control Flow

The parser trims leading whitespace, requires `//@`, optionally parses `[revision]`, rejects comma-separated revisions with a suggested split, then determines the directive name by stopping at the first colon, space, or end of string. Later helpers expose either `name: value` or `name remark` syntax without reparsing the whole line.

## Dependencies

The module depends on `camino::Utf8Path`, `fmt`, and `LineNumber`.

## Integration Points

`FileDirectives::from_file_contents()` calls `line_directive()` for each source line. All directive handlers consume `DirectiveLine` accessors. Early validation uses `display()` for diagnostics.

## Risks

The parser only supports a single revision selector per directive. Empty directive names are possible for a bare `//@` line, which then fails known-name checks. `remark_after_space()` and `value_after_colon()` are mutually syntax-sensitive and do not trim automatically.

## Test and Build Signals

`directives/tests.rs` covers multiple-revision rejection, trailing directive detection, and revision applicability indirectly. Successful suite collection confirms ordinary `//@`, `//@[rev]`, and `//@ [rev]` forms work.
