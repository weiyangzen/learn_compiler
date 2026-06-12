# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/test_attrs.rs

## Purpose
Parses built-in test harness attributes and several test-only rustc attributes.

## Important APIs/data structures
Parsers include `IgnoreParser`, `ShouldPanicParser`, `ReexportTestHarnessMainParser`, `RustcAbiParser`, `RustcDelayedBugFromInsideQueryParser`, `RustcEvaluateWhereClausesParser`, `TestRunnerParser`, and `RustcTestMarkerParser`.

## Control flow
`ignore` accepts word or name-value string reason and warns on malformed list forms. `should_panic` accepts word, name-value string, or `expected = "..."` list form. Test harness main and runner parse string/path inputs. `rustc_abi` requires a one-item list of `debug` or `assert_eq`. Other markers use the no-args adapter.

## Dependencies
Uses `RustcAbiAttrKind`, `ILL_FORMED_ATTRIBUTE_INPUT`, common parser prelude, and HIR path cloning for test runner paths.

## Integration points
The Rust test harness, compiletest, ABI debugging, and internal query tests consume these attributes.

## Risks
Some malformed historical forms are warnings for compatibility rather than hard parser failures. Target policies distinguish crate-level harness controls from function-level test markers.

## Test/build signals
Cover ignore/should-panic reason forms, malformed compatibility warnings, test runner path parsing, rustc ABI option validation, crate-vs-function target checks, and no-args marker validation.
