# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1118-using-forward-decl.rs

## Purpose
This Rust expectation validates bindgen output for forward declarations, regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1118-using-forward-decl` test case. 

## Important APIs and Data Structures
- Structs: `nsTArray_base`, `nsTArray`, `nsIContent`
- Type aliases: `c`
- Public functions/methods: `Gecko_GetAnonymousContentForElement`
- Impl targets: `Default`
- Public fields: `d`, `_base`, `foo`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; `Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; symbol remapping through `#[link_name]`; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation; forward declarations risk mismatching opaque handles with later concrete definitions.

## Test and Build Signals
Contains 82 lines of expected output; has compile-time layout assertions; records derive set `Debug, Copy, Clone`; must parse and type-check extern ABI declarations.
