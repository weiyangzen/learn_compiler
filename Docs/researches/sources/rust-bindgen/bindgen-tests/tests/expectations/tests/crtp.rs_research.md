# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/crtp.rs

## Purpose
This expectation captures C++ class, template, constructor, inheritance, or canonical-name lowering into Rust FFI structs, aliases, extern thunks, and layout checks.
The file is a generated Rust expectation with 53 line(s), 4 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `Base`, `Derived`, `BaseWithDestructor`, `DerivedFromBaseWithDestructor`.

## Control Flow
- The file is mostly declarative: structs, aliases, constants, and layout assertions are consumed by compilation rather than by runtime Rust logic.

## Dependencies
- only Rust core/std language items and generated declarations in this file.

## Integration Points
- Downstream FFI code uses the generated record types (`Base`, `Derived`, `BaseWithDestructor`, `DerivedFromBaseWithDestructor`) as ABI-compatible mirrors of C/C++ layout.

## Risks
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.

## Test/Build Signals
- 6 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
