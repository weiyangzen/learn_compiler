# Research: sources/rust/src/tools/clippy/tests/ui/wildcard_imports_cfgtest.rs

## Purpose
Small cfg/test-specific wildcard import fixture ensuring test-only contexts and cfg-gated imports are linted or exempted correctly. The source currently has 20 lines and 387 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: cfg attributes, wildcard imports, and test-harness visibility. Named items include function `foofoo`, function `barbar`, function `main`, module `outer`, module `inner`. Active Clippy lint markers found: `clippy::let_unit_value`, `clippy::unnecessary_wraps`, `clippy::wildcard_imports`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
only the Rust compiler, Clippy lint driver, and compiletest UI harness.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
marked `//@check-pass`, so the fixture must compile without diagnostics beyond expected lint allowances. Relevant directives/attributes include: //@check-pass; //@compile-flags: --test; #![warn(clippy::wildcard_imports)]; #![allow(unused, clippy::unnecessary_wraps, clippy::let_unit_value)].
