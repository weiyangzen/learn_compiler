# Research: sources/rust-bindgen/bindgen-tests/tests/tests.rs

## Purpose
`tests.rs` is the main Rust integration-test harness for bindgen header expectations. It generates bindings for test headers, formats them, compares them to checked-in expectation files, verifies CLI roundtripping, and includes targeted tests for builder behavior, environment flags, depfiles, preprocessing, and generated wrapper sources.

## Important APIs/Data Structures
- `format_code()` parses generated Rust with `syn` and formats it with `prettyplease`.
- `error_diff_mismatch()` and `show_diff()` report colored inline diffs and optionally overwrite or open diff-tool outputs.
- `BuilderState` carries a `bindgen::Builder` plus an optional parse-callback lookup key.
- `create_bindgen_builder()` reads `// bindgen-*` directives from headers and converts CLI-style flags into a builder through `builder_from_flags`.
- `compare_generated_header()` selects libclang-version-specific or default expectation files, generates actual bindings, and optionally re-runs through command-line flag roundtrip.
- `test_header!` defines generated tests included from `OUT_DIR/tests.rs`.

## Control Flow
For generated header tests, `test_header!` calls `create_bindgen_builder()`, then `compare_generated_header()`. Builder creation scans header comments for extra flags, macOS-only gating, and named parse callbacks, ensures a default `--target=x86_64-unknown-linux`, prepends harness defaults, and builds a `BuilderState`. Comparison locates the most specific expectation for the active libclang version, generates and formats actual bindings, diffs or overwrites on mismatch, and repeats generation from `Builder::command_line_flags()` unless roundtrip is disabled. Additional standalone tests exercise environment clang args, inline header contents, multiple headers, macro fallback, include hygiene, depfile emission, preprocessed dumps, command-line multiple header serialization, and static-function wrapper source generation.

## Dependencies
- Depends on bindgen APIs: `Builder`, `builder_from_flags`, and `clang_version`.
- Uses `syn`, `prettyplease`, `similar`, `owo_colors`, `shlex`, `tempfile`, and standard filesystem/process APIs.
- Loads generated test declarations from `concat!(env!("OUT_DIR"), "/tests.rs")`.
- Uses `parse_callbacks::lookup()` for named parse-callback fixtures.
- Some tests depend on external scripts or files, such as `../ci/no-includes.sh` and generated wrapper expectations.

## Integration Points
- Bridges header fixture comments to the real CLI parser, so tests validate both API and CLI flag paths.
- Chooses expectation directories based on libclang feature/version to account for upstream AST/codegen differences.
- Supports developer workflows through `BINDGEN_OVERWRITE_EXPECTED`, `BINDGEN_TESTS_DIFFTOOL`, and `BINDGEN_DISABLE_ROUNDTRIP_TEST`.
- Verifies generated bindings as formatted Rust source, while some tests additionally compile generated static wrapper C/Rust-adjacent artifacts.

## Risks
- Expectation lookup is sensitive to header names, libclang version detection, and directory layout.
- Automatic overwriting can mask regressions if `BINDGEN_OVERWRITE_EXPECTED=1` is set unintentionally.
- Tests assume the default target `x86_64-unknown-linux` unless overridden, which intentionally normalizes output but may hide host-specific behavior.
- Roundtrip checks rely on `Builder::command_line_flags()` staying complete and parseable.

## Test/Build Signals
- Primary pass signal is exact formatted equality between generated bindings and expectation files.
- Mismatches print colored inline diffs and fail unless expectations are overwritten.
- Standalone tests assert env args, header contents, depfiles, preprocessed input dumps, command-line reconstruction, and wrapper source generation behavior.
- `no_system_header_includes` is ignored on Windows because it shells out to a Unix script.
