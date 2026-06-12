# Research: sources/rust/tests/rustdoc-json/fns/generics.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON function signature coverage for generics. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `one_generic_param_fn`, function `one_synthetic_generic_param_fn`, trait `Wham`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set wham_id = "$.index[?(@.name=='Wham')].id"`, `//@ is    "$.index[?(@.name=='one_generic_param_fn')].inner.function.generics.where_predicates" []`, `//@ count "$.index[?(@.name=='one_generic_param_fn')].inner.function.generics.params[*]" 1`, `//@ is    "$.index[?(@.name=='one_generic_param_fn')].inner.function.generics.params[0].name" '"T"'`, `//@ is    "$.index[?(@.name=='one_generic_param_fn')].inner.function.generics.params[0].kind.type.is_synthetic" false`, `//@ is    "$.index[?(@.name=='one_generic_param_fn')].inner.function.generics.params[0].kind.type.bounds[0].trait_bound.trait.id" $wham_id`, `//@ is    "$.index[?(@.name=='one_generic_param_fn')].inner.function.sig.inputs" '[["w", {"generic": "T"}]]'`, `//@ is    "$.index[?(@.name=='one_synthetic_generic_param_fn')].inner.function.generics.where_predicates" []`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 20 lines, read directly from the listed source file.
- Visible harness directives include `//@ set wham_id = "$.index[?(@.name=='Wham')].id"`, `//@ is    "$.index[?(@.name=='one_generic_param_fn')].inner.function.generics.where_predicates" []`, `//@ count "$.index[?(@.name=='one_generic_param_fn')].inner.function.generics.params[*]" 1`, `//@ is    "$.index[?(@.name=='one_generic_param_fn')].inner.function.generics.params[0].name" '"T"'`, `//@ is    "$.index[?(@.name=='one_generic_param_fn')].inner.function.generics.params[0].kind.type.is_synthetic" false`, `//@ is    "$.index[?(@.name=='one_generic_param_fn')].inner.function.generics.params[0].kind.type.bounds[0].trait_bound.trait.id" $wham_id`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
