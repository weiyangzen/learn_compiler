# Research: sources/meson/mesonbuild/cargo/cfg.py

## Purpose

`cfg.py` parses and evaluates Rust `cfg(...)` expressions used in Cargo target-specific dependency tables. It lets the Cargo interpreter decide which `[target.'cfg(...)'.dependencies]` entries apply to the current Rust compiler configuration.

## Important APIs and Data Structures

- `TokenType` enumerates lexical tokens: parentheses, strings, identifiers, `all`, `any`, `not`, comma, equals, and `cfg`.
- `lexer(raw)` converts a raw cfg expression into token tuples.
- IR dataclasses model parsed expressions: `IR`, `String`, `Identifier`, `Equal`, `Any`, `All`, and `Not`.
- `parse(ast)` converts token streams into IR using `_parse()` and Meson's `lookahead()`.
- `eval_cfg(raw, cfgs)` evaluates raw text against a dictionary of compiler cfg keys and values.

## Control Flow

`lexer()` scans characters, splitting on whitespace, parentheses, commas, equals signs, and quotes. `_parse()` consumes the lookahead token stream recursively: identifiers become boolean checks, `identifier = "value"` becomes `Equal`, `any()` and `all()` gather comma-separated child expressions, `not()` negates one child, and `cfg(...)` unwraps one nested expression. `_eval_cfg()` then recursively evaluates the IR against the active cfg map.

## Dependencies

The module depends on `dataclasses`, `enum`, typing, and `mesonlib.MesonBugException` plus `lookahead`. It does not query rustc itself; cfg values are supplied by the caller, primarily `cargo/interpreter.py`.

## Integration Points

`Interpreter._prepare_package()` calls `eval_cfg()` for each target-specific dependency condition after `Interpreter._get_cfgs()` collects rustc cfgs and external `--cfg` arguments. This is the bridge between Rust conditional dependency syntax and Meson's dependency graph.

## Risks

The lexer/parser implements a focused subset of Rust cfg syntax and relies on assertions for malformed expressions, so invalid or newer syntax may produce internal-style failures rather than user-friendly diagnostics. The cfg map stores one string per key, which can lose information for cfg keys with multiple values. Quoted string handling is simple and does not implement complex escape semantics.

## Test and Build Signals

Tests should cover identifiers, equality checks, nested `all`, `any`, `not`, wrapper `cfg(...)`, whitespace variations, and disabled/enabled target dependency tables. Cross-build tests should verify host/build machine cfg selection and propagation of `--cfg` flags from Rust external args.
