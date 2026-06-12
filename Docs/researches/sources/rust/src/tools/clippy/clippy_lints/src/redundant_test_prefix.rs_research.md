# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_test_prefix.rs

## Purpose
Implements `REDUNDANT_TEST_PREFIX`, warning when `#[test]` functions are named with a redundant `test_` prefix.

## Important APIs/Data Structures
`name_conflicts` checks same-module function names and calls in the test body. `is_invalid_ident` validates the prefix-trimmed identifier against keywords and lexer identifier rules.

## Control Flow
`check_fn` only handles item functions, skips macro expansions, requires the name to start with `test_`, and verifies the function is a test. It then suggests either removing the prefix, using a fallback name if there is a conflict, or only showing help when the resulting identifier would be invalid.

## Dependencies
Uses `clippy_utils::is_test_function`, HIR module lookup, expression traversal, rustc lexer identifier validation, editions, symbols, and diagnostic suggestions.

## Integration Points
Runs only on compiled test functions, so users must run Clippy with tests/all-targets for coverage. It integrates with rustc test detection and module item lookup.

## Risks
Name conflict detection is intentionally local and also guards against accidental recursion from body calls. Suggested names are `MaybeIncorrect` because renaming may require external references.

## Test/Build Signals
Tests should cover test and non-test functions, invalid trimmed names, keyword names, same-module conflicts, recursive call conflicts, macro spans, methods/closures ignored, and `cargo clippy --tests` behavior.
