# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum-forward-ref.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering, forward declarations. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum-forward-ref` test case. 

## Important APIs and Data Structures
- Type aliases: `Foo`, `Bar`, `Baz`, `Qux`
- Constants: `Foo_A`, `Bar_B`, `Baz_C`
- Public functions/methods: `f`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
enum backing type or constant value changes can silently alter ABI expectations; ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation; forward declarations risk mismatching opaque handles with later concrete definitions.

## Test and Build Signals
Contains 11 lines of expected output; must parse and type-check extern ABI declarations.
