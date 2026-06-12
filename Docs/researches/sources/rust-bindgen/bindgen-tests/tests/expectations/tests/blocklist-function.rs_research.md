# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/blocklist-function.rs

## Purpose
This expectation verifies bindgen blocklist behavior: selected declarations are suppressed while dependent visible types, namespaces, or wrappers remain usable.
The file is a generated Rust expectation with 28 line(s), 0 struct(s), 0 union(s), 0 enum(s), 0 type alias(es), 0 constant(s), 0 static item(s), and 1 public function/helper declaration(s).

## Important APIs/Data Structures
- Modules: `root`.
- Functions/method helpers: `NamespacedFunction`.

## Control Flow
- Extern declarations contain no Rust bodies; runtime control transfers directly to linked C/C++ symbols or generated method thunks.

## Dependencies
- only Rust core/std language items and generated declarations in this file.

## Integration Points
- External callers link against generated function declarations such as `NamespacedFunction`.
- Modules (`root`) preserve namespace or constified-enum scoping expected by generated users.

## Risks
- The emitted API exposes raw pointers, mutable statics, or unsafe helper paths, so downstream callers must uphold C aliasing, lifetime, and initialization rules.
- Layout assertions are target-sensitive; platform ABI, pointer width, or Rust layout changes can make the expectation fail at compile time.
- Blocklist regressions can either leak suppressed symbols or over-suppress dependent declarations that visible APIs still need.

## Test/Build Signals
- 2 compile-time layout assertion strings check size, alignment, and/or field offsets.
- Anonymous const blocks force layout validation during compilation.
- Extern blocks validate that generated declarations type-check, though linked symbols are not executed by this expectation file.
- `#[repr(C)]` annotations are part of the ABI compatibility signal.
- As an expectation file, any diff in emitted symbol names, derives, ABI strings, or literal types is a meaningful bindgen regression or intentional baseline update.
