# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/class_nested.rs

## Purpose
This expectation captures C++ class, template, constructor, inheritance, or canonical-name lowering into Rust FFI structs, aliases, extern thunks, and layout checks.
The file is a generated Rust expectation with 105 line(s), 7 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 2 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `A`, `A_B`, `A_D`, `A_C`, `D`, `Templated`, `Templated_Templated_inner`.
- Statics: `var`, `baz`.

## Control Flow
- Extern declarations contain no Rust bodies; runtime control transfers directly to linked C/C++ symbols or generated method thunks.
- Manual `Default` implementations allocate uninitialized storage, zero-fill it with `write_bytes`, and then assume initialization to mimic C zero initialization.

## Dependencies
- `::std::os::raw` C primitive aliases.
- `std::mem::MaybeUninit` for zeroed default constructors.
- `std::mem::offset_of!` layout assertions.
- `std::marker::PhantomData` for zero-sized generic ownership markers.

## Integration Points
- Generated globals expose C storage through Rust symbols such as `var`, `baz`.
- Downstream FFI code uses the generated record types (`A`, `A_B`, `A_D`, `A_C`, `D`, `Templated`, `Templated_Templated_inner`) as ABI-compatible mirrors of C/C++ layout.

## Risks
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.

## Test/Build Signals
- 13 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- Extern blocks validate that generated declarations type-check, though linked symbols are not executed by this expectation file.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
