# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/c-unwind-abi-override.rs

## Purpose
This expectation verifies ABI and calling-convention emission for extern functions, function pointers, or fields carrying platform-specific call conventions.
The file is a generated Rust expectation with 10 line(s), 0 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 3 public function/helper declaration(s).

## Important APIs/Data Structures
- Functions/method helpers: `foo`, `bar`, `baz`.

## Control Flow
- Extern declarations contain no Rust bodies; runtime control transfers directly to linked C/C++ symbols or generated method thunks.

## Dependencies
- Rust `extern "C-unwind"` ABI support.

## Integration Points
- External callers link against generated function declarations such as `foo`, `bar`, `baz`.

## Risks
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.
- Calling-convention support is platform- and compiler-version-sensitive, especially for non-default ABIs.

## Test/Build Signals
- Extern blocks validate that generated declarations type-check, though linked symbols are not executed by this expectation file.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
