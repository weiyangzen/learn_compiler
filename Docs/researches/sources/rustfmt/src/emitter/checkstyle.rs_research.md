# Research: sources/rustfmt/src/emitter/checkstyle.rs

## Purpose
`checkstyle.rs` emits rustfmt mismatches as Checkstyle-compatible XML records.

## Important APIs/data structures
`CheckstyleEmitter` implements `Emitter`. `output_checkstyle_file` writes one `<file>` element and one warning `<error>` per expected diff line. It uses `XmlEscaped` from the sibling `xml` module to escape formatted source in XML attributes.

## Control flow
`emit_header` writes the XML declaration and opens the `<checkstyle version="4.3">` root. `emit_formatted_file` computes a zero-context diff with `make_diff`, then delegates to `output_checkstyle_file`. `emit_footer` closes the root element. Inside each mismatch, only `DiffLine::Expected` creates an error; context and original/resulting lines are ignored.

## Dependencies
The file depends on the shared emitter types, `rustfmt_diff::{make_diff, Mismatch, DiffLine}`, and XML escaping.

## Integration points
This emitter is selected by `EmitMode::Checkstyle`. It integrates with CI systems that consume Checkstyle XML and with rustfmt's diff generator for line numbers and expected text.

## Risks
The file name is interpolated directly in the `<file name="...">` attribute without `XmlEscaped`, while messages are escaped. Non-XML-safe filename characters could break output. The emitter returns the default `EmitterResult`, so `has_diff` is not reported even when XML errors were emitted.

## Test/build signals
Inline tests cover empty file records and multi-file output under one XML root. They also indirectly exercise message escaping for quoted strings.
