# Research: sources/rust-clippy/tests/ui/init_numbered_fields.rs

## Purpose
This UI test exercises `clippy::init_numbered_fields` coverage for init numbered fields scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::init_numbered_fields
- Functions: main
- Structs: TupleStruct, TupleStructVec, S
- Macros: tuple_struct_init
- API families used: iterator adapters, collection APIs, numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::init_numbered_fields)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::init_numbered_fields, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 62 lines, 1317 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::init_numbered_fields)].
- Inline comments mark expected behavior, including: This shouldn't lint because it's in a macro; This should lint; This should also lint and order the fields correctly; Ok because of default initializer; Ok because it's in macro; Issue #12367.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
