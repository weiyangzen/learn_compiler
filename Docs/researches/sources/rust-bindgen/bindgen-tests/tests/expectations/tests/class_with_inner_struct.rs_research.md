# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/class_with_inner_struct.rs

## Purpose
This expectation captures C++ class, template, constructor, inheritance, or canonical-name lowering into Rust FFI structs, aliases, extern thunks, and layout checks.
The file is a generated Rust expectation with 235 line(s), 8 struct(s), 3 union(s), 1 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `A`, `A_Segment`, `B`, `B_Segment`, `C`, `C__bindgen_ty_1__bindgen_ty_1`, `C__bindgen_ty_1__bindgen_ty_2`, `C_Segment`.
- Unions: `A__bindgen_ty_1`, `A__bindgen_ty_2`, `C__bindgen_ty_1`.
- Enums: `StepSyntax`.

## Control Flow
- Manual `Default` implementations allocate uninitialized storage, zero-fill it with `write_bytes`, and then assume initialization to mimic C zero initialization.

## Dependencies
- `::std::os::raw` C primitive aliases.
- `std::mem::MaybeUninit` for zeroed default constructors.
- `std::mem::offset_of!` layout assertions.

## Integration Points
- Downstream FFI code uses the generated record types (`A`, `A_Segment`, `B`, `B_Segment`, `C`, `C__bindgen_ty_1__bindgen_ty_1`, `C__bindgen_ty_1__bindgen_ty_2`, `C_Segment`, and 3 more) as ABI-compatible mirrors of C/C++ layout.

## Risks
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.

## Test/Build Signals
- 41 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
