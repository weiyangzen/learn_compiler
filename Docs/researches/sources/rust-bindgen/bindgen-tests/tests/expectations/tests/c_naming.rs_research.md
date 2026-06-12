# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/c_naming.rs

## Purpose
This expectation verifies naming and primitive type translation at the C/C++ boundary, including aliases, escaped names, and generated FFI signatures.
The file is a generated Rust expectation with 47 line(s), 1 struct(s), 1 union(s), 0 enum(s), 3 type alias(es), 1 constant(s), 0 static item(s), and 3 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `struct_a`.
- Unions: `union_b`.
- Type aliases: `a`, `b`, `enum_c`.
- Constants: `enum_c_A`.
- Functions/method helpers: `takes_a`, `takes_b`, `takes_c`.

## Control Flow
- Extern declarations contain no Rust bodies; runtime control transfers directly to linked C/C++ symbols or generated method thunks.
- Manual `Default` implementations allocate uninitialized storage, zero-fill it with `write_bytes`, and then assume initialization to mimic C zero initialization.

## Dependencies
- `::std::os::raw` C primitive aliases.
- `std::mem::MaybeUninit` for zeroed default constructors.
- `std::mem::offset_of!` layout assertions.

## Integration Points
- External callers link against generated function declarations such as `takes_a`, `takes_b`, `takes_c`.
- Downstream FFI code uses the generated record types (`struct_a`, `union_b`) as ABI-compatible mirrors of C/C++ layout.
- Type aliases (`a`, `b`, `enum_c`) preserve C typedef and enum-module names for call signatures and constants.

## Risks
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.

## Test/Build Signals
- 7 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- Extern blocks validate that generated declarations type-check, though linked symbols are not executed by this expectation file.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
