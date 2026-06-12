# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/class_with_enum.rs

## Purpose
This expectation captures C++ class, template, constructor, inheritance, or canonical-name lowering into Rust FFI structs, aliases, extern thunks, and layout checks.
The file is a generated Rust expectation with 14 line(s), 1 struct(s), 0 union(s), 0 enum(s), 1 type alias(es), 2 constant(s), 0 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `A`.
- Type aliases: `A_B`.
- Constants: `A_B_B1`, `A_B_B2`.

## Control Flow
- Constants are compile-time values only, so there is no runtime control flow beyond users reading the emitted symbols.

## Dependencies
- `::std::os::raw` C primitive aliases.

## Integration Points
- Downstream FFI code uses the generated record types (`A`) as ABI-compatible mirrors of C/C++ layout.
- Type aliases (`A_B`) preserve C typedef and enum-module names for call signatures and constants.

## Risks
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.

## Test/Build Signals
- 2 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
