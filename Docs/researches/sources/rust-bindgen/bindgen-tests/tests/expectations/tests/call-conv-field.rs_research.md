# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/call-conv-field.rs

## Purpose
This expectation verifies ABI and calling-convention emission for extern functions, function pointers, or fields carrying platform-specific call conventions.
The file is a generated Rust expectation with 30 line(s), 1 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 1 public function/helper declaration(s).

## Important APIs/Data Structures
- Structs: `JNINativeInterface_`.
- Functions/method helpers: `bar`.

## Control Flow
- Extern declarations contain no Rust bodies; runtime control transfers directly to linked C/C++ symbols or generated method thunks.

## Dependencies
- `::std::os::raw` C primitive aliases.
- `std::mem::offset_of!` layout assertions.
- Rust `extern "stdcall"` ABI support.

## Integration Points
- External callers link against generated function declarations such as `bar`.
- Downstream FFI code uses the generated record types (`JNINativeInterface_`) as ABI-compatible mirrors of C/C++ layout.

## Risks
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.
- Calling-convention support is platform- and compiler-version-sensitive, especially for non-default ABIs.

## Test/Build Signals
- 4 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- Extern blocks validate that generated declarations type-check, though linked symbols are not executed by this expectation file.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
