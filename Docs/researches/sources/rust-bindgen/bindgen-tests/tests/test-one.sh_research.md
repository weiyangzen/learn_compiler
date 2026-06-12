# Research: sources/rust-bindgen/bindgen-tests/tests/test-one.sh

## Purpose
`test-one.sh` is a developer helper for running a single bindgen header test by fuzzy filename match. It generates bindings, dumps supporting IR/AST artifacts, diffs against the expected Rust file, compiles the generated bindings as tests, and runs their layout tests.

## Important APIs/Data Structures
- `unique_fuzzy_file()` resolves one matching header under `./tests/headers`.
- `TEST`, `BINDINGS`, and `TEST_BINDINGS_BINARY` hold the selected input, temporary generated Rust path, and temporary compiled test binary.
- `FLAGS` combines `// bindgen-flags:` directives from the header with defaults mirroring the Rust harness.
- External tools used include `bindgen`, `dot`, `diff`, `rustc`, `find`, `egrep`, and `mktemp`.

## Control Flow
The script validates that exactly one argument was passed, changes to the bindgen-tests crate root, and exports `RUST_BACKTRACE=1`. It locates a unique matching header, creates temporary output paths, extracts per-header bindgen flags, prepends default derive/raw-line flags, and invokes `../target/debug/bindgen` with IR, Graphviz, Clang AST, prettyplease formatting, and output options. It renders `ir.dot` to `ir.png`, prints the input and generated bindings, diffs against the corresponding expectation, then compiles and executes the generated bindings test binary.

## Dependencies
- Assumes it is run from `bindgen-tests/tests` or can `cd` there via `dirname "$0"`.
- Requires a debug bindgen binary at `../target/debug/bindgen`.
- Requires Graphviz `dot` and a Rust compiler in `PATH`.
- Depends on the `tests/headers` and `tests/expectations/tests` directory convention.

## Integration Points
- Mirrors `tests.rs` defaults for `--with-derive-default` and raw allow attributes so ad hoc runs resemble the full test harness.
- Produces `ir.dot`, `ir.png`, and Clang AST output for local debugging of parser/codegen behavior.
- Maps `.h`/`.hpp` headers to expectation `.rs` files through path substitution.

## Risks
- `eval` is used to invoke bindgen with assembled flags, so malformed or hostile header flags could affect shell evaluation.
- The fuzzy match must resolve exactly one file, which is convenient but can fail as the header set grows.
- The script is Unix shell specific and is not portable to Windows without a shell environment.

## Test/Build Signals
- A successful run means bindgen generated output, Graphviz rendered the IR, `rustc --test` compiled the bindings, and the generated test binary passed.
- The diff stage is informational because it uses `diff ... || true`; expectation mismatches do not stop later compile/test checks.
- Build failures point to missing `../target/debug/bindgen`, missing `dot`, invalid generated Rust, or failing generated layout tests.
