# Research: sources/rust/tests/ui/macros/expand-full-in-format-str.rs

## Purpose
This UI test covers `expand-full-in-format-str` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: https://github.com/rust-lang/rust/issues/98291.

## Important APIs/Data Structures
- Local macros: `_a`, `_env_name`, `wrap`.
- Custom macro invocations: `a`, `env_name`, `wrap`.
- Built-in or standard macros exercised: `env`, `format_args`, `include`, `include_bytes`, `include_str`, `option_env`.
- Function contexts: `main`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `a`, `env`, `env_name`, `format_args`, `include`, `include_bytes`, `include_str`, `option_env`, ...` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- `use` imports: `_a as a`, `_env_name as env_name`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.
- Format machinery changes can alter both expansion temporaries and parser diagnostics.
- Relative path and expansion-context changes can break include/module resolution.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
