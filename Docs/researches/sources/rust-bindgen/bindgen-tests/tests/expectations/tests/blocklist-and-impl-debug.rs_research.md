# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/blocklist-and-impl-debug.rs

## Purpose
This expectation verifies bindgen blocklist behavior: selected declarations are suppressed while dependent visible types, namespaces, or wrappers remain usable.
The file is a generated Rust expectation with 33 line(s), 2 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `BlocklistMe`, `ShouldManuallyImplDebug`.

## Control Flow
- Manual `Default` implementations allocate uninitialized storage, zero-fill it with `write_bytes`, and then assume initialization to mimic C zero initialization.

## Dependencies
- `std::mem::MaybeUninit` for zeroed default constructors.
- `std::mem::offset_of!` layout assertions.

## Integration Points
- Downstream FFI code uses the generated record types (`BlocklistMe`, `ShouldManuallyImplDebug`) as ABI-compatible mirrors of C/C++ layout.

## Risks
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.
- Blocklist regressions can either leak suppressed symbols or over-suppress dependent declarations that visible APIs still need.

## Test/Build Signals
- 3 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
