# Research: sources/rust/src/tools/compiletest/src/rustdoc_gui_test.rs

## Purpose
This module is an isolation layer allowing the separate `rustdoc-gui-test` tool to reuse compiletest directive parsing for a narrow subset of directives, currently compile flags and run flags.

## Important APIs/Data Structures
- `RustdocGuiTestProps` exposes `compile_flags` and `run_flags`.
- `RustdocGuiTestProps::from_file` parses a test file through compiletest `TestProps`.
- `incomplete_config_for_rustdoc_gui_test` constructs a dummy `Config` sufficient for current directive parsing needs.

## Control Flow
`from_file` converts the input path to `Utf8Path`, builds an incomplete config, parses `TestProps::from_file`, destructures out compile and run flags, and returns the small public struct. The config builder fills nearly every `Config` field with defaults or dummy paths and selects `TestMode::RustdocHtml` plus `TestSuite::Ui`.

## Dependencies
The module depends on `camino`, `std::path::Path`, `common::{CodegenBackend, Config, TestMode, TestSuite}`, and `directives::TestProps`.

## Integration Points
This is used by `src/tools/rustdoc-gui-test` rather than normal compiletest execution. It intentionally decouples rustdoc GUI tests from compiletest internals while still sharing directive syntax.

## Risks
- The config is explicitly incomplete; any newly used directive that relies on real config data may parse incorrectly.
- Comments note the relationship is awkward and should eventually become independent or a real compiletest mode.
- Dummy mode/suite choices can make unsupported directives silently meaningless or fail unexpectedly.

## Test/Build Signals
Useful signals are successful parsing of rustdoc GUI fixtures' `compile-flags` and `run-flags`. There are no direct tests in this file; breakage would likely appear in the rustdoc-gui-test tool.
