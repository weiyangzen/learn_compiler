# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/dash_language.rs

## Purpose
This expectation verifies naming and primitive type translation at the C/C++ boundary, including aliases, escaped names, and generated FFI signatures.
The file is a generated Rust expectation with 6 line(s), 1 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `Foo`.

## Control Flow
- The file is mostly declarative: structs, aliases, constants, and layout assertions are consumed by compilation rather than by runtime Rust logic.

## Dependencies
- `::std::os::raw` C primitive aliases.

## Integration Points
- Downstream FFI code uses the generated record types (`Foo`) as ABI-compatible mirrors of C/C++ layout.

## Risks
- The main risk is expectation drift: regenerated bindgen output may differ in names, literal types, derives, or layout constants even when the source header intent is unchanged.

## Test/Build Signals
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
