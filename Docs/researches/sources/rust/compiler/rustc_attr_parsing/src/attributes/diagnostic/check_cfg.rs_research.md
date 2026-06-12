# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/diagnostic/check_cfg.rs

## Purpose
Builds diagnostics for unexpected `cfg` names and values under `--check-cfg`. It does not parse attributes itself; it turns session check-cfg state plus offending name/value spans into structured error payloads.

## Important APIs/data structures
Key entry points are `unexpected_cfg_name`, `unexpected_cfg_value`, and `possible_well_known_names_for_cfg_value`. Helper enums `FilterWellKnownNames` and `EscapeQuotes` steer suggestion formatting, while `MAX_CHECK_CFG_NAMES_OR_VALUES` bounds displayed alternatives unless `check_cfg_all_expected` is enabled.

## Control flow
Name diagnostics collect expected cfg names, search for close matches, special-case Cargo feature cfgs, `version = "..."` misuse, and miscapitalized booleans, then attach Cargo or rustc invocation help. Value diagnostics require an expected-values entry for the cfg name, choose between changing name, changing value, removing value, or removing condition, and add feature/build-script help when appropriate.

## Dependencies
Uses `rustc_session::Session`, `ExpectedValues`, macro expansion metadata, edit-distance matching, and diagnostics from `crate::errors`.

## Integration points
Called by cfg validation code after parsing determines that a cfg name or value is unexpected. Output objects are consumed by rustc's diagnostic emitter.

## Risks
Suggestion quality depends on `sess.check_config.expecteds` and well-known-name filtering. Cargo/build-script heuristics use crate-name and invocation detection, so edge builds may receive imperfect help.

## Test/build signals
Exercise with check-cfg UI tests covering Cargo feature hints, external macro spans, misspelled names/values, boolean casing, `version(...)` syntax, and truncation behavior.
