# Research: sources/rust-clippy/tests/ui/incompatible_msrv.rs

## Purpose
This UI test exercises `clippy::incompatible_msrv`, `clippy::msrv`, `clippy::incompatible` coverage for incompatible msrv scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::incompatible_msrv, clippy::msrv, clippy::incompatible
- Functions: foo, bad_type_msrv, test, issue12273, core_special_treatment, lang_items, issue14212, cstr_and_cstring_ok, local_msrv_change_suggestion, feature_enable_14425, non_fn_items, msrv_non_ok_in_const
- Macros: my_panic
- API families used: iterator adapters, collection APIs, numeric casts/arithmetic, synchronization/futures, path/io APIs, pointer/raw APIs, macros

## Control Flow
- Entry/driver functions include foo, test, issue12273, issue14212, main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.
- Async functions create futures whose captures and yield points are analyzed at compile time.

## Dependencies
- Crate attributes: #![warn(clippy::incompatible_msrv)]; #![feature(custom_inner_attributes)]; #![allow(stable_features)]; #![feature(strict_provenance)] // For use in test; #![clippy::msrv = "1.3.0"]
- Imports: std::cell::Cell; std::collections::HashMap; std::collections::hash_map::Entry; std::future::Future; std::thread::sleep; std::time::Duration

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::incompatible_msrv, clippy::msrv, clippy::incompatible, allowing the harness to run the focused scenario without external setup.

## Risks
- MSRV annotations or helper functions make suggestion availability version-dependent.
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.
- Unsafe or raw-pointer cases are present; preserving type and ownership semantics matters more than cosmetic rewrites.
- Async desugaring can move captured values across yield points, making Send-ness and lifetime diagnostics sensitive.

## Test/Build Signals
- Source size: 188 lines, 4709 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::incompatible_msrv)]; #![feature(custom_inner_attributes)]; #![allow(stable_features)]; #![feature(strict_provenance)] // For use in test; #![clippy::msrv = "1.3.0"].
- Inline comments mark expected behavior, including: ~^ incompatible_msrv; ~| NOTE: `-D clippy::incompatible-msrv` implied by `-D warnings`; ~| HELP: to override `-D warnings` add `#[allow(clippy::incompatible_msrv)]`; Should warn for `sleep` but not for `Duration` (which was added in `1.3.0`).; Do not lint code coming from `core` macros expanding into `core` function calls; But still lint code calling `core` functions directly.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
