# Research: sources/rust-clippy/tests/ui/fn_params_excessive_bools.rs

## Purpose
This UI test exercises `clippy::fn_params_excessive_bools`, `clippy::too_many_arguments` coverage for fn params excessive bools scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::fn_params_excessive_bools, clippy::too_many_arguments
- Functions: f, fff, k, g, h, e, t, i, main, n, nn
- Structs: S
- Traits: Trait
- Impl blocks: S, Trait for S
- Macros: foo
- API families used: collection APIs, numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::fn_params_excessive_bools)]; #![allow(clippy::too_many_arguments)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::fn_params_excessive_bools, clippy::too_many_arguments, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.
- Unsafe or raw-pointer cases are present; preserving type and ownership semantics matters more than cosmetic rewrites.

## Test/Build Signals
- Source size: 60 lines, 2035 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::fn_params_excessive_bools)]; #![allow(clippy::too_many_arguments)].
- Inline comments mark expected behavior, including: Should not lint, most of the time users have no control over extern function signatures; should warn for trait functions with and without body; Should not lint because the trait might not be changeable by the user; We only lint in the trait definition.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
