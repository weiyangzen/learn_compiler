# Research: sources/rust/tests/rustdoc-json/attrs/deprecated.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON attribute coverage for deprecated. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `not`, function `raw`, function `equals_string`, function `since`, function `note`, function `since_and_note`, function `note_and_since`, function `neither_but_parens`.
- Attributes that affect rustdoc/compiler behavior: `#[deprecated]`, `#[deprecated = "here is a reason"]`, `#[deprecated(since = "yoinks ago")]`, `#[deprecated(note = "7")]`, `#[deprecated(since = "tomorrow", note = "sorry")]`, `#[deprecated(note = "your welcome", since = "a year from tomorrow")]`, `#[deprecated()]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='not')].attrs" []`, `//@ is "$.index[?(@.name=='not')].deprecation" null`, `//@ is "$.index[?(@.name=='raw')].attrs" []`, `//@ is "$.index[?(@.name=='raw')].deprecation" '{"since": null, "note": null}'`, `//@ is "$.index[?(@.name=='equals_string')].attrs" []`, `//@ is "$.index[?(@.name=='equals_string')].deprecation" '{"since": null, "note": "here is a reason"}'`, `//@ is "$.index[?(@.name=='since')].attrs" []`, `//@ is "$.index[?(@.name=='since')].deprecation" '{"since": "yoinks ago", "note": null}'`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[deprecated]`, `#[deprecated = "here is a reason"]`, `#[deprecated(since = "yoinks ago")]`, `#[deprecated(note = "7")]`, `#[deprecated(since = "tomorrow", note = "sorry")]`, `#[deprecated(note = "your welcome", since = "a year from tomorrow")]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 38 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='not')].attrs" []`, `//@ is "$.index[?(@.name=='not')].deprecation" null`, `//@ is "$.index[?(@.name=='raw')].attrs" []`, `//@ is "$.index[?(@.name=='raw')].deprecation" '{"since": null, "note": null}'`, `//@ is "$.index[?(@.name=='equals_string')].attrs" []`, `//@ is "$.index[?(@.name=='equals_string')].deprecation" '{"since": null, "note": "here is a reason"}'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
