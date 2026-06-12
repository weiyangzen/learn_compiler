# Research: sources/rust/tests/rustdoc-json/traits/implementors.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON trait coverage for implementors. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: Wham for George Michael.

## Important APIs/Data Structures
- Declared Rust surface: struct `GeorgeMichael`, trait `Wham`, impl block for `Wham for GeorgeMichael`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set wham = "$.index[?(@.name=='Wham')].id"`, `//@ set gmWham = "$.index[?(@.docs=='Wham for George Michael')].id"`, `//@ set gm = "$.index[?(@.name=='GeorgeMichael')].id"`, `//@ has "$.index[?(@.name=='GeorgeMichael')].inner.struct.impls[*]" $gmWham`, `//@ is "$.index[?(@.name=='Wham')].inner.trait.implementations[*]" $gmWham`, `//@ is "$.index[?(@.docs == 'Wham for George Michael')].inner.impl.trait.id" $wham`, `//@ is "$.index[?(@.docs == 'Wham for George Michael')].inner.impl.for.resolved_path.id" $gm`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 18 lines, read directly from the listed source file.
- Visible harness directives include `//@ set wham = "$.index[?(@.name=='Wham')].id"`, `//@ set gmWham = "$.index[?(@.docs=='Wham for George Michael')].id"`, `//@ set gm = "$.index[?(@.name=='GeorgeMichael')].id"`, `//@ has "$.index[?(@.name=='GeorgeMichael')].inner.struct.impls[*]" $gmWham`, `//@ is "$.index[?(@.name=='Wham')].inner.trait.implementations[*]" $gmWham`, `//@ is "$.index[?(@.docs == 'Wham for George Michael')].inner.impl.trait.id" $wham`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
