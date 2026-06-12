# Research: sources/rust/src/tools/compiletest/src/directives/tests.rs

## Purpose

`directives/tests.rs` is the main unit-test suite for compiletest directive parsing, validation, condition matching, and selected config-derived capability checks.

## Important APIs and Data Structures

- `ConfigBuilder` builds realistic `Config` values through `parse_config()`.
- Helpers such as `make_test_description()`, `parse_early_props()`, `check_ignore()`, and `run_path()` exercise production code paths.
- Tests cover `DirectivesCache`, `FileDirectives`, `EarlyProps`, `EditionRange`, `KNOWN_DIRECTIVE_NAMES_SET`, LLVM version parsing, ignore/only handling, and needs handling.

## Control Flow

Most tests construct a config, parse inline directive text, then inspect whether the resulting `CollectedTestDesc` is ignored or whether early parsing panics. Version and edition tests call parser helpers directly. Known/unknown directive tests load fixtures from `test-auxillary`.

## Dependencies

The file depends on many compiletest internals: `Config`, `Debugger`, `TestMode`, directive modules, executor description types, `semver`, `camino`, and the `TEST_RUSTC` environment variable configured by bootstrap.

## Integration Points

These tests are the regression net for the directive files in this group. They also exercise target cfg querying and compiler `--print` outputs through the real `Config` path.

## Risks

Because `ConfigBuilder::build()` invokes real config parsing and requires `TEST_RUSTC`, these are closer to integration tests than pure unit tests. Some cases depend on current target metadata, supported crate types, and backend mnemonic query behavior.

## Test and Build Signals

Passing this file indicates handler names are registered, external ignores are known, revisions are validated, LLVM versions/ranges parse, common target conditions behave, needs directives skip as intended, early validation catches unknown/trailing directives, and edition range selection is stable.
