# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bitfield_pack_offset.rs

## Purpose
This expectation verifies generated Rust for C/C++ bitfields, including storage units, accessor methods, packing/alignment, and compile-time layout assertions.
The file is a generated Rust expectation with 879 line(s), 2 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 21 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `__BindgenBitfieldUnit`, `A`.
- Functions/method helpers: `get_bit`, `set_bit`, `get`, `set`, `set_const`, `firmness`, `set_firmness`, `color`, `set_color`, `weedsBonus`, `set_weedsBonus`, `pestsBonus`, and 9 more.
- Bitfield helper API: `new`, `get_bit`, `set_bit`, `get`, `set`, const generic accessors, and generated per-field accessors.

## Control Flow
- Bitfield accessors route reads and writes through `get`, `set`, `get_bit`, and generated field-specific getter/setter wrappers; endian branches adjust bit numbering for big- and little-endian targets.
- Manual `Default` implementations allocate uninitialized storage, zero-fill it with `write_bytes`, and then assume initialization to mimic C zero initialization.

## Dependencies
- `::std::os::raw` C primitive aliases.
- `std::mem::MaybeUninit` for zeroed default constructors.
- `std::mem::offset_of!` layout assertions.
- bindgen-generated `__BindgenBitfieldUnit` bit storage helper.

## Integration Points
- External callers link against generated function declarations such as `get_bit`, `set_bit`, `get`, `set`, `set_const`, `firmness`, and 15 more.
- Downstream FFI code uses the generated record types (`__BindgenBitfieldUnit`, `A`) as ABI-compatible mirrors of C/C++ layout.

## Risks
- Bit offsets, packed storage sizes, and endian-specific bit numbering are fragile; a small generator change can silently alter ABI-visible field values.
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.

## Test/Build Signals
- 5 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
