# Research: sources/rust-bindgen/bindgen/options/mod.rs

## Purpose
This module is the central bindgen option registry. Its `options!` macro declares `BindgenOptions`, default values, `Builder` setter methods, and command-line roundtrip serialization for each option.

## Important APIs/data structures
Key APIs are `BindgenOptions::default`, `Builder::command_line_flags`, and the many generated `Builder` methods such as `header`, `clang_arg`, `allowlist_type`, `rust_target`, and `formatter`. Important data types include `RegexSet`, `CodegenConfig`, `RustTarget`, `RustEdition`, `RustFeatures`, `Formatter`, `DepfileSpec`, and `Rc<dyn ParseCallbacks>`.

## Control flow
The macro expands field declarations into a struct, a default implementation, and setter methods. `command_line_flags` emits the last header first, serializes each option through `AsArgs` or custom closures, adds `--experimental` when built with that feature, then appends `--`, clang args, and earlier headers via `-include`.

## Dependencies
It depends on bindgen codegen enums, target-feature logic, parse callbacks, depfile configuration, and the local `helpers` and `as_args` submodules. It also uses `std::env`, `PathBuf`, `Path`, and `Rc`.

## Integration points
Almost every bindgen generation phase reads `BindgenOptions`. CLI tests depend on `command_line_flags` faithfully roundtripping public builder state. Regex-backed allowlists, blocklists, ABI overrides, field attributes, and callback-provided CLI args integrate this module with parsing and code generation.

## Risks
Adding an option requires keeping defaults, builder behavior, CLI serialization, feature gating, and test expectations aligned. Some setters intentionally mutate related options, such as `derive_ord` affecting `derive_partialord`; changing these couplings can alter generated bindings. Header ordering is special and easy to break.

## Test/build signals
Signals include bindgen CLI roundtrip tests, generated-binding tests, `cargo check`, and any tests comparing regenerated bindings. `ci/test.sh` also checks for dirty generated output after test execution.
