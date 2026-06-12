# Research: sources/rust/tests/rustdoc-json/reexport/private_twice_one_inline.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for private twice one inline. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: Hack A; Hack B.

## Important APIs/Data Structures
- Declared Rust surface: module `bar`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(inline)]`.
- Imports/re-exports: `use foo::Foo`, `extern crate pub_struct as foo`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ aux-build:pub-struct.rs`, `//@ set crate_use_id = "$.index[?(@.docs=='Hack A')].id"`, `//@ set foo_id = "$.index[?(@.docs=='Hack A')].inner.use.id"`, `//@ set bar_id = "$.index[?(@.name=='bar')].id"`, `//@ is "$.index[?(@.docs=='Hack B')].inner.use.id" $foo_id`, `//@ set bar_use_id = "$.index[?(@.docs=='Hack B')].id"`, `//@ ismany "$.index[?(@.name=='bar')].inner.module.items[*]" $bar_use_id`, `//@ ismany "$.index[?(@.inner.use)].id" $crate_use_id $bar_use_id`.
- Source-level dependencies/imports: `use foo::Foo`, `extern crate pub_struct as foo`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(inline)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 23 lines, read directly from the listed source file.
- Visible harness directives include `//@ aux-build:pub-struct.rs`, `//@ set crate_use_id = "$.index[?(@.docs=='Hack A')].id"`, `//@ set foo_id = "$.index[?(@.docs=='Hack A')].inner.use.id"`, `//@ set bar_id = "$.index[?(@.name=='bar')].id"`, `//@ is "$.index[?(@.docs=='Hack B')].inner.use.id" $foo_id`, `//@ set bar_use_id = "$.index[?(@.docs=='Hack B')].id"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
