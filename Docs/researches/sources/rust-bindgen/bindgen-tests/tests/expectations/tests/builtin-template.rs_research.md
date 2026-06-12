# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/builtin-template.rs

## Purpose
This expectation verifies bindgen handling for a C++ builtin template by reducing `std_make_integer_sequence` to an opaque scalar alias.
The file is a generated Rust expectation with 2 line(s), 0 struct(s), 0 union(s), 0 enum(s), 1 type alias(es), 0 constant(s), 0 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Type aliases: `std_make_integer_sequence`.

## Control Flow
- The file is mostly declarative: structs, aliases, constants, and layout assertions are consumed by compilation rather than by runtime Rust logic.

## Dependencies
- only Rust core/std language items and generated declarations in this file.

## Integration Points
- Type aliases (`std_make_integer_sequence`) preserve C typedef and enum-module names for call signatures and constants.

## Risks
- The main risk is expectation drift: regenerated bindgen output may differ in names, literal types, derives, or layout constants even when the source header intent is unchanged.

## Test/Build Signals
- Successful parsing/type-checking of the generated Rust is the primary signal for this expectation.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
