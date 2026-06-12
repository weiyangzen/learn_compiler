# Research: sources/rust/tests/rustdoc-json/reexport/same_name_different_types.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for same name different types. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: Foo the struct; Foo the function.

## Important APIs/Data Structures
- Declared Rust surface: function `Foo`, struct `Foo`, module `nested`.
- Attributes that affect rustdoc/compiler behavior: `#[allow(non_snake_case)]`.
- Imports/re-exports: `use Foo as Bar`, `use nested::Foo`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set foo_struct = "$.index[?(@.docs == 'Foo the struct')].id"`, `//@ set foo_fn = "$.index[?(@.docs == 'Foo the function')].id"`, `//@ ismany "$.index[?(@.inner.use.name == 'Foo')].inner.use.id" $foo_fn $foo_struct`, `//@ ismany "$.index[?(@.inner.use.name == 'Bar')].inner.use.id" $foo_fn $foo_struct`, `//@ count "$.index[?(@.inner.use.name == 'Foo')]" 2`, `//@ count "$.index[?(@.inner.use.name == 'Bar')]" 2`.
- Source-level dependencies/imports: `use Foo as Bar`, `use nested::Foo`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[allow(non_snake_case)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 22 lines, read directly from the listed source file.
- Visible harness directives include `//@ set foo_struct = "$.index[?(@.docs == 'Foo the struct')].id"`, `//@ set foo_fn = "$.index[?(@.docs == 'Foo the function')].id"`, `//@ ismany "$.index[?(@.inner.use.name == 'Foo')].inner.use.id" $foo_fn $foo_struct`, `//@ ismany "$.index[?(@.inner.use.name == 'Bar')].inner.use.id" $foo_fn $foo_struct`, `//@ count "$.index[?(@.inner.use.name == 'Foo')]" 2`, `//@ count "$.index[?(@.inner.use.name == 'Bar')]" 2`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
