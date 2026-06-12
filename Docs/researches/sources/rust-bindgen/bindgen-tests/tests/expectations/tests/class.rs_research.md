# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/class.rs

## Purpose
This expectation captures C++ class, template, constructor, inheritance, or canonical-name lowering into Rust FFI structs, aliases, extern thunks, and layout checks.
The file is a generated Rust expectation with 377 line(s), 12 struct(s), 1 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 6 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `__IncompleteArrayField`, `C`, `C_with_zero_length_array`, `C_with_zero_length_array_2`, `C_with_incomplete_array`, `C_with_incomplete_array_2`, `C_with_zero_length_array_and_incomplete_array`, `C_with_zero_length_array_and_incomplete_array_2`, `WithDtor`, `IncompleteArrayNonCopiable`, `WithUnion`, `RealAbstractionWithTonsOfMethods`.
- Unions: `Union`.
- Functions/method helpers: `as_ptr`, `as_mut_ptr`, `RealAbstractionWithTonsOfMethods_bar`, `RealAbstractionWithTonsOfMethods_bar1`, `RealAbstractionWithTonsOfMethods_bar2`, `RealAbstractionWithTonsOfMethods_sta`.
- Flexible-array helper API: `new`, `as_ptr`, `as_mut_ptr`, `as_slice`, and `as_mut_slice`.

## Control Flow
- Extern declarations contain no Rust bodies; runtime control transfers directly to linked C/C++ symbols or generated method thunks.
- Manual `Default` implementations allocate uninitialized storage, zero-fill it with `write_bytes`, and then assume initialization to mimic C zero initialization.
- Flexible-array helpers convert the zero-sized tail marker to raw pointers or slices only when the caller supplies a length.

## Dependencies
- `::std::os::raw` C primitive aliases.
- `std::mem::MaybeUninit` for zeroed default constructors.
- `std::mem::offset_of!` layout assertions.
- bindgen-generated `__IncompleteArrayField` flexible-array helper.
- `std::marker::PhantomData` for zero-sized generic ownership markers.

## Integration Points
- External callers link against generated function declarations such as `as_ptr`, `as_mut_ptr`, `RealAbstractionWithTonsOfMethods_bar`, `RealAbstractionWithTonsOfMethods_bar1`, `RealAbstractionWithTonsOfMethods_bar2`, `RealAbstractionWithTonsOfMethods_sta`.
- Downstream FFI code uses the generated record types (`__IncompleteArrayField`, `C`, `C_with_zero_length_array`, `C_with_zero_length_array_2`, `C_with_incomplete_array`, `C_with_incomplete_array_2`, `C_with_zero_length_array_and_incomplete_array`, `C_with_zero_length_array_and_incomplete_array_2`, and 5 more) as ABI-compatible mirrors of C/C++ layout.

## Risks
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.

## Test/Build Signals
- 49 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- Extern blocks validate that generated declarations type-check, though linked symbols are not executed by this expectation file.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
