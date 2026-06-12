# Research: sources/rust-clippy/tests/ui/functions.rs

## Purpose
This UI test exercises `clippy::missing_safety_doc`, `clippy::uninlined_format_args` coverage for functions scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::missing_safety_doc, clippy::uninlined_format_args
- Functions: good, bad, bad_multiline, extern_fn, ptr, good_method, bad_method, private, public, type_alias, public_ok, public_unsafe
- Structs: Bar
- Traits: Foo
- Impl blocks: Bar, Foo for Bar
- API families used: format!/println!/write! family, numeric casts/arithmetic, pointer/raw APIs

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(clippy::missing_safety_doc, clippy::uninlined_format_args)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::missing_safety_doc, clippy::uninlined_format_args, allowing the harness to run the focused scenario without external setup.

## Risks
- Unsafe or raw-pointer cases are present; preserving type and ownership semantics matters more than cosmetic rewrites.

## Test/Build Signals
- Source size: 135 lines, 3290 bytes.
- Lint levels are declared with crate attributes, including #![allow(clippy::missing_safety_doc, clippy::uninlined_format_args)].
- Inline comments mark expected behavior, including: don't lint extern fns; ok, we don’t want to warn implementations.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
