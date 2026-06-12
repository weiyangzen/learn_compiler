# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/decl_extern_int_twice.rs

## Purpose
This expectation is a focused bindgen generated-output baseline for the named C/C++ construct, keeping the emitted Rust API and layout stable.
The file is a generated Rust expectation with 4 line(s), 0 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 1 static item(s), and 0 public function/helper declaration(s).

## Important APIs/Data Structures
- Statics: `foo`.

## Control Flow
- Extern declarations contain no Rust bodies; runtime control transfers directly to linked C/C++ symbols or generated method thunks.

## Dependencies
- `::std::os::raw` C primitive aliases.

## Integration Points
- Generated globals expose C storage through Rust symbols such as `foo`.

## Risks
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.

## Test/Build Signals
- Extern blocks validate that generated declarations type-check, though linked symbols are not executed by this expectation file.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
