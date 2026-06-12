# Research: sources/rust/tests/rustdoc-json/type/inherent_associated_type_projections.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON type coverage for inherent associated type projections. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: param_bool; param_bool_proj; param_i32.

## Important APIs/Data Structures
- Declared Rust surface: function `test`, struct `Parametrized`, type alias `Proj`, impl block for `Parametrized<bool>`, impl block for `Parametrized<i32>`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set Parametrized = '$.index[?(@.name=="Parametrized")].id'`, `//@ count "$.index[?(@.name=='test')].inner.function.sig.inputs[*]" 1`, `//@ is "$.index[?(@.name=='test')].inner.function.sig.inputs[0][0]" '"_"'`, `//@ is '$.index[?(@.name=="test")].inner.function.sig.inputs[0][1].qualified_path.self_type.resolved_path.id' $Parametrized`, `//@ is '$.index[?(@.name=="test")].inner.function.sig.inputs[0][1].qualified_path.self_type.resolved_path.args.angle_bracketed.args[0].type.primitive' \"i32\"`, `//@ is '$.index[?(@.name=="test")].inner.function.sig.inputs[0][1].qualified_path.name' '"Proj"'`, `//@ is '$.index[?(@.name=="test")].inner.function.sig.inputs[0][1].qualified_path.trait' null`, `//@ set param_bool = '$.index[?(@.docs=="param_bool")].id'`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 33 lines, read directly from the listed source file.
- Visible harness directives include `//@ set Parametrized = '$.index[?(@.name=="Parametrized")].id'`, `//@ count "$.index[?(@.name=='test')].inner.function.sig.inputs[*]" 1`, `//@ is "$.index[?(@.name=='test')].inner.function.sig.inputs[0][0]" '"_"'`, `//@ is '$.index[?(@.name=="test")].inner.function.sig.inputs[0][1].qualified_path.self_type.resolved_path.id' $Parametrized`, `//@ is '$.index[?(@.name=="test")].inner.function.sig.inputs[0][1].qualified_path.self_type.resolved_path.args.angle_bracketed.args[0].type.primitive' \"i32\"`, `//@ is '$.index[?(@.name=="test")].inner.function.sig.inputs[0][1].qualified_path.name' '"Proj"'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
