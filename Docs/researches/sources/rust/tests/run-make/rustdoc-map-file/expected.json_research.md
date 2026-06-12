# Research: sources/rust/tests/run-make/rustdoc-map-file/expected.json

## Purpose
This JSON file is structured test data / target specification for the `rustdoc-map-file` run-make scenario; it supplies declarative values consumed by the harness or compiler invocation. The source is 5 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Top-level JSON keys: `foo/macro.foo!.html`, `foo/private/struct.Quz.html`, `foo/hidden/struct.Bar.html`.
- Notable scalar/shape values: `foo/macro.foo!.html` = `foo/macro.foo.html`; `foo/private/struct.Quz.html` = `foo/struct.Quz.html`; `foo/hidden/struct.Bar.html` = `foo/struct.Bar.html`.

## Control Flow
- There is no executable control flow. The compiler or harness reads the keys as configuration and branches according to target/spec validation rules.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustdoc-map-file/foo.rs`.
- Consumers depend on this JSON schema using the top-level keys listed above.

## Integration Points
- This file integrates with the `rustdoc-map-file` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `foo.rs`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.
- It also touches custom target or target-spec validation paths.

## Risks
- JSON target/spec fixtures are brittle by design: key names, data layout strings, and validation diagnostics must remain aligned with compiler expectations.
- The file is very small, so its filename and placement may be as important as its contents.

## Test/Build Signals
- Successful parsing by the compiler/harness, or the expected validation failure for malformed specs, is the relevant signal.
