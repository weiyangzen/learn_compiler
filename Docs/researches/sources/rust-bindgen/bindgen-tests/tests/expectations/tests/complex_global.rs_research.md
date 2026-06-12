# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/complex_global.rs

## Purpose
This expectation verifies C complex and floating-point type lowering into bindgen helper structures and Rust scalar fields.
The file is a generated Rust expectation with 16 line(s), 1 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 3 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `__BindgenComplex`.
- Statics: `globalValueFloat`, `globalValueDouble`, `globalValueLongDouble`.

## Control Flow
- Extern declarations contain no Rust bodies; runtime control transfers directly to linked C/C++ symbols or generated method thunks.

## Dependencies
- only Rust core/std language items and generated declarations in this file.

## Integration Points
- Generated globals expose C storage through Rust symbols such as `globalValueFloat`, `globalValueDouble`, `globalValueLongDouble`.
- Downstream FFI code uses the generated record types (`__BindgenComplex`) as ABI-compatible mirrors of C/C++ layout.

## Risks
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.

## Test/Build Signals
- Extern blocks validate that generated declarations type-check, though linked symbols are not executed by this expectation file.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
