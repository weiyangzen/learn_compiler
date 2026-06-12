# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/default_visibility_crate.rs

## Purpose
This expectation is a focused bindgen generated-output baseline for the named C/C++ construct, keeping the emitted Rust API and layout stable.
The file is a generated Rust expectation with 668 line(s), 3 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 5 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `__BindgenBitfieldUnit`, `Point`, `Color`.
- Functions/method helpers: `get_bit`, `set_bit`, `get`, `set`, `set_const`.
- Bitfield helper API: `new`, `get_bit`, `set_bit`, `get`, `set`, const generic accessors, and generated per-field accessors.

## Control Flow
- Bitfield accessors route reads and writes through `get`, `set`, `get_bit`, and generated field-specific getter/setter wrappers; endian branches adjust bit numbering for big- and little-endian targets.

## Dependencies
- `::std::os::raw` C primitive aliases.
- bindgen-generated `__BindgenBitfieldUnit` bit storage helper.

## Integration Points
- External callers link against generated function declarations such as `get_bit`, `set_bit`, `get`, `set`, `set_const`.
- Downstream FFI code uses the generated record types (`__BindgenBitfieldUnit`, `Point`, `Color`) as ABI-compatible mirrors of C/C++ layout.

## Risks
- Bit offsets, packed storage sizes, and endian-specific bit numbering are fragile; a small generator change can silently alter ABI-visible field values.
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.

## Test/Build Signals
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
