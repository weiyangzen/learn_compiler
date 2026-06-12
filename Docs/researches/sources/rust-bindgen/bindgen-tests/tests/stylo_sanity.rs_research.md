# Research: sources/rust-bindgen/bindgen-tests/tests/stylo_sanity.rs

## Purpose
`stylo_sanity.rs` is a heavyweight integration sanity test proving that bindgen can generate bindings for the large Stylo C++ header. It intentionally does not compare output against an expectation file because the generated surface is too large and unstable for readable diffs.

## Important APIs/Data Structures
- `sanity_check_can_generate_stylo_bindings()` is the only test function.
- `bindgen::builder()` configures generation with timing, header selection, allowlists, blocklists, raw lines, and generation options.
- `Instant` records elapsed generation time for optional diagnostics.
- The builder chain names many Gecko/Servo types that are either blocklisted or reintroduced with `raw_line` aliases/imports.

## Control Flow
The test is compiled only for non-debug builds, without extra assertions, and only under the internal libclang 9 or libclang 16 testing features. When active, it starts a timer, builds a `bindgen::Builder` for `tests/stylo.hpp`, allows only `Servo_.*` and `Gecko_.*` functions, blocklists a large set of external Gecko/Servo types, injects raw Rust declarations for the blocklisted names, and finally calls `generate()`. A successful generation is the test pass condition.

## Dependencies
- Depends on the bindgen public builder API from the local crate.
- Depends on `tests/stylo.hpp` through `CARGO_MANIFEST_DIR`.
- The injected raw lines assume external modules such as `nsstring` and `gecko_bindings` exist for the generated output context.
- Test availability depends on Cargo features that pin internal libclang compatibility expectations.

## Integration Points
- Exercises the parser, IR construction, allowlist/blocklist filtering, raw-line emission, and codegen paths together on a real-world-scale C++ input.
- Provides a performance smoke signal through `time_phases(true)` and the optional timing `panic!` mentioned by the file comment.
- Complements the expectation-based tests by covering a larger input where textual golden output is impractical.

## Risks
- The test is gated out in common debug and default feature configurations, so regressions may only appear in release-style CI jobs.
- The long blocklist/raw-line list is brittle with respect to Stylo or Gecko type naming changes.
- Because the output is not compiled or diffed here, this test primarily catches generation failures rather than semantic binding regressions.

## Test/Build Signals
- Passing signal is that `builder.generate()` succeeds for `stylo.hpp` in the configured release/libclang feature matrix.
- Build signal includes cfg gating on `debug_assertions`, `__testing_only_extra_assertions`, `__testing_only_libclang_9`, and `__testing_only_libclang_16`.
- Optional timing output is available by uncommenting the `panic!` described in the header comment.
