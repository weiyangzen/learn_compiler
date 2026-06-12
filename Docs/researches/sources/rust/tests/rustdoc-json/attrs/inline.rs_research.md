# Research: sources/rust/tests/rustdoc-json/attrs/inline.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON attribute coverage for inline. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `just_inline`, function `inline_always`, function `inline_never`.
- Attributes that affect rustdoc/compiler behavior: `#[attr = Inline(Hint)]`, `#[inline]`, `#[attr = Inline(Always)]`, `#[inline(always)]`, `#[attr = Inline(Never)]`, `#[inline(never)]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='just_inline')].attrs" '[{"other": "#[attr = Inline(Hint)]"}]'`, `//@ is "$.index[?(@.name=='inline_always')].attrs" '[{"other": "#[attr = Inline(Always)]"}]'`, `//@ is "$.index[?(@.name=='inline_never')].attrs" '[{"other": "#[attr = Inline(Never)]"}]'`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[attr = Inline(Hint)]`, `#[inline]`, `#[attr = Inline(Always)]`, `#[inline(always)]`, `#[attr = Inline(Never)]`, `#[inline(never)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 11 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='just_inline')].attrs" '[{"other": "#[attr = Inline(Hint)]"}]'`, `//@ is "$.index[?(@.name=='inline_always')].attrs" '[{"other": "#[attr = Inline(Always)]"}]'`, `//@ is "$.index[?(@.name=='inline_never')].attrs" '[{"other": "#[attr = Inline(Never)]"}]'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
