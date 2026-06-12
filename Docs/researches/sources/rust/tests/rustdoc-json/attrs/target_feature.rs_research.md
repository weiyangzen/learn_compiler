# Research: sources/rust/tests/rustdoc-json/attrs/target_feature.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON attribute coverage for target feature. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `test1`, function `test2`, function `test3`, function `test4`, function `test5`, function `test_unsafe_fn`, function `safe_assoc_fn`, function `unsafe_assoc_fn`, struct `Example`, impl block for `Example`.
- Attributes that affect rustdoc/compiler behavior: `#[target_feature(enable = "avx")]`, `#[target_feature(enable = "avx,avx2")]`, `#[target_feature(enable = "avx", enable = "avx2")]`, `#[target_feature(enable = "avx", enable = "avx2,avx512f")]`, `#[target_feature(enable = "avx2")]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='test1')].inner.function.header.is_unsafe" false`, `//@ count "$.index[?(@.name=='test1')].attrs[*]" 1`, `//@ is    "$.index[?(@.name=='test1')].attrs[*].target_feature.enable" '["avx"]'`, `//@ is "$.index[?(@.name=='test2')].inner.function.header.is_unsafe" false`, `//@ count "$.index[?(@.name=='test2')].attrs[*]" 1`, `//@ is    "$.index[?(@.name=='test2')].attrs[*].target_feature.enable" '["avx", "avx2"]'`, `//@ is "$.index[?(@.name=='test3')].inner.function.header.is_unsafe" false`, `//@ count "$.index[?(@.name=='test3')].attrs[*]" 1`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[target_feature(enable = "avx")]`, `#[target_feature(enable = "avx,avx2")]`, `#[target_feature(enable = "avx", enable = "avx2")]`, `#[target_feature(enable = "avx", enable = "avx2,avx512f")]`, `#[target_feature(enable = "avx2")]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 49 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='test1')].inner.function.header.is_unsafe" false`, `//@ count "$.index[?(@.name=='test1')].attrs[*]" 1`, `//@ is    "$.index[?(@.name=='test1')].attrs[*].target_feature.enable" '["avx"]'`, `//@ is "$.index[?(@.name=='test2')].inner.function.header.is_unsafe" false`, `//@ count "$.index[?(@.name=='test2')].attrs[*]" 1`, `//@ is    "$.index[?(@.name=='test2')].attrs[*].target_feature.enable" '["avx", "avx2"]'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
