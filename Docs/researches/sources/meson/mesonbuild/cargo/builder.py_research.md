# Research: sources/meson/mesonbuild/cargo/builder.py

## Purpose

`builder.py` provides a small factory for constructing Meson parser AST nodes programmatically. The Cargo interpreter uses it to translate Cargo metadata into a synthetic `meson.build` representation without string-concatenating Meson source.

## Important APIs and Data Structures

- `Builder(filename)` carries the generated source filename used in stub tokens.
- `_token()` and `_symbol()` create low-location `mparser.Token` and `SymbolNode` instances.
- Literal and collection builders include `string()`, `number()`, `bool()`, `array()`, and `dict()`.
- Expression and statement builders include `identifier()`, `assign()`, `plusassign()`, `function()`, `method()`, `equal()`, `not_equal()`, `in_()`, `not_in()`, `or_()`, `and_()`, `not_()`, `plus()`, `if_()`, `foreach()`, and `block()`.

## Control Flow

Callers instantiate `Builder` with the path of the Cargo manifest being translated, then create `mparser` nodes directly. Positional and keyword arguments are attached to `ArgumentNode` objects, blocks receive ordered line lists, and control-flow helpers compose existing nodes into `if` and `foreach` clauses. All generated tokens use placeholder line/column positions, so the generated AST is structural rather than source-location accurate.

## Dependencies

The module depends on `mesonbuild.mparser` node classes and token types. It imports `builtins` only for type checking the boolean builder.

## Integration Points

`cargo/interpreter.py` uses this builder for `project()`, `import()`, `subdir()`, `dependency()`, Rust module calls, feature checks, dependency overrides, and generated `meson/meson.build` hooks. Any foreign-build translator that wants to emit Meson AST can reuse the same helpers.

## Risks

The builder must match `mparser` constructor contracts. If parser node signatures change, generated AST construction will fail at runtime. Because token locations are stubbed as `-1`, diagnostics from generated nodes may be less precise. Keyword dictionaries use generated identifier nodes as keys, so callers must pass valid Meson keyword names. The `dict()` helper depends on `ArgumentNode.set_kwarg_no_check()` and does not validate duplicate or invalid keys.

## Test and Build Signals

Signals include Cargo interpreter tests that render or execute generated AST, parser unit tests that accept these nodes, and smoke tests for representative function/method calls, arrays, dictionaries, conditionals, and loops. A failure usually appears as an `mparser` constructor/type error or invalid generated Meson semantics.
