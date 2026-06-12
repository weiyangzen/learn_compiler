# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/blocklist-file.rs

## Purpose
This expectation verifies bindgen blocklist behavior: selected declarations are suppressed while dependent visible types, namespaces, or wrappers remain usable.
The file is a generated Rust expectation with 39 line(s), 2 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `SizedIntegers`, `StructWithBlocklistedFwdDecl`.

## Control Flow
- The file is mostly declarative: structs, aliases, constants, and layout assertions are consumed by compilation rather than by runtime Rust logic.

## Dependencies
- `std::mem::offset_of!` layout assertions.

## Integration Points
- Downstream FFI code uses the generated record types (`SizedIntegers`, `StructWithBlocklistedFwdDecl`) as ABI-compatible mirrors of C/C++ layout.

## Risks
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.
- Blocklist regressions can either leak suppressed symbols or over-suppress dependent declarations that visible APIs still need.

## Test/Build Signals
- 8 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
