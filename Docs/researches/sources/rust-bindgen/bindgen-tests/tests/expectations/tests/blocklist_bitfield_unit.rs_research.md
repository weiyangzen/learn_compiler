# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/blocklist_bitfield_unit.rs

## Purpose
This expectation verifies bindgen blocklist behavior: selected declarations are suppressed while dependent visible types, namespaces, or wrappers remain usable.
The file is a generated Rust expectation with 120 line(s), 1 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 5 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `C`.
- Functions/method helpers: `b1`, `set_b1`, `b2`, `set_b2`, `new_bitfield_1`.
- Bitfield helper API: `new`, `get_bit`, `set_bit`, `get`, `set`, const generic accessors, and generated per-field accessors.

## Control Flow
- Bitfield accessors route reads and writes through `get`, `set`, `get_bit`, and generated field-specific getter/setter wrappers; endian branches adjust bit numbering for big- and little-endian targets.

## Dependencies
- `::std::os::raw` C primitive aliases.
- `std::mem::offset_of!` layout assertions.
- bindgen-generated `__BindgenBitfieldUnit` bit storage helper.

## Integration Points
- External callers link against generated function declarations such as `b1`, `set_b1`, `b2`, `set_b2`, `new_bitfield_1`.
- Downstream FFI code uses the generated record types (`C`) as ABI-compatible mirrors of C/C++ layout.

## Risks
- Bit offsets, packed storage sizes, and endian-specific bit numbering are fragile; a small generator change can silently alter ABI-visible field values.
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.
- Blocklist regressions can either leak suppressed symbols or over-suppress dependent declarations that visible APIs still need.

## Test/Build Signals
- 4 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
