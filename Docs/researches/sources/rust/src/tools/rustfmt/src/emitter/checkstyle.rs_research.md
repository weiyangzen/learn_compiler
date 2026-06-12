# Research: sources/rust/src/tools/rustfmt/src/emitter/checkstyle.rs

## Purpose

`emitter/checkstyle.rs` emits formatting mismatches in Checkstyle-compatible XML.

## Important APIs and Data Structures

- `CheckstyleEmitter` implements the shared `Emitter` trait.
- `output_checkstyle_file` writes one `<file>` element and its `<error>` children.
- It consumes `Mismatch` and `DiffLine` values from `rustfmt_diff`.

## Control Flow

The emitter header writes the XML declaration and opening `<checkstyle>` element. For each formatted file, it computes a zero-context diff, opens a `<file name="...">` element, and emits an `<error>` for each expected line in each mismatch. Resulting and context lines are ignored. The footer closes the checkstyle document.

## Dependencies

The module depends on the parent emitter API, `rustfmt_diff::make_diff`, `Mismatch`, `DiffLine`, and `xml::XmlEscaped` for XML-safe error messages.

## Integration Points

This is selected for `EmitMode::Checkstyle`. CI systems and editor integrations can consume the XML to report formatting warnings by line. `emitter/checkstyle/xml.rs` is a private helper module used only here.

## Risks

Only expected lines are reported, so multi-line replacements become multiple warning entries with incremented expected line numbers. Filename interpolation is not escaped in this file, so unusual file names could be risky for strict XML consumers. The emitter returns default `EmitterResult`, so diff presence is represented in XML rather than through `has_diff`.

## Test/Build Signals

Tests verify empty file records and a single XML tree spanning multiple formatted files. XML escaping has separate tests in the `xml.rs` helper.
