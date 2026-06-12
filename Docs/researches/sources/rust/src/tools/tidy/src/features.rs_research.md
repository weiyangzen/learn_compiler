# Research: sources/rust/src/tools/tidy/src/features.rs

## Purpose

`features.rs` implements tidy's feature-gate consistency check. It validates language and library feature declarations, gate-test coverage for unstable language features, stabilization-version policy, duplicate/conflicting feature declarations, and environment variable documentation discovery used by unstable-book generation.

## Important APIs and Data Structures

The central data types are `Status` (`Accepted`, `Removed`, `Unstable`), `Feature`, `Features = HashMap<String, Feature>`, and `CollectedFeatures`. Public entry points include `check`, `collect_lib_features`, `collect_lang_features`, and `collect_env_vars`. Helper APIs include `find_attr_val`, `test_filen_gate`, `map_lib_features`, `get_and_check_lib_features`, `format_features`, and `get_version_and_channel`. `Feature` records status, `since`, gate-test coverage, tracking issue, source location, and optional description.

## Control Flow

`check` starts a `features` diagnostic, collects language features from `rustc_feature/src/{accepted,removed,unstable}.rs`, collects and validates library features from `library`, scans UI/rustdoc test directories for `gate-test-*` comments or filename-derived gate tests, then emits errors for unstable language features without gate tests. It also compares each feature's `since` version against `src/version` and `src/ci/channel`. Language collection parses tuple-like feature table entries and feature-group comments; library collection walks Rust library files and parses `stable`, `unstable`, and `rustc_const_unstable` attributes.

## Dependencies

The module depends on `regex`, `std::collections`, `NonZeroU32`, `PathBuf`, `crate::diagnostics`, and `crate::walk`. It imports the local `features::version::Version` parser. It assumes Rust-tree layouts for `compiler/rustc_feature`, `library`, `tests`, `src/version`, and `src/ci/channel`.

## Integration Points

`main.rs` runs this check after most parallel checks drain, because its `CollectedFeatures` output is passed into `unstable_book::check`. The module's library feature collector is also exposed for unstable-book generation. Its gate-test scanning integrates with compiletest naming and comments in `tests/ui`, `tests/ui-fulldeps`, `tests/rustdoc-ui`, and `tests/rustdoc-html`.

## Risks

The parser is intentionally lightweight and can be confused by unusual multiline attributes or feature-table formatting changes. `map_lib_features` panics on invalid nonzero issue parsing in some paths. Version/channel logic is sensitive to release branching: `CURRENT_RUSTC_VERSION` is required on nightly for current-version stabilizations but forbidden on non-nightly channels.

## Test and Build Signals

Signals are `x test tidy`, unit tests in `features/tests.rs` and `features/version/tests.rs`, and release-channel tidy runs. Verbose tidy output lists collected feature rows when no errors are present.
