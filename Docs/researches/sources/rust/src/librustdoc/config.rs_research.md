# Research: sources/rust/src/librustdoc/config.rs

## Purpose
This file parses rustdoc command-line options and converts them into rustdoc-specific `Options`, HTML/JSON `RenderOptions`, and an `InputMode`. It owns most CLI validation for output formats, doctest options, external HTML/theme files, merge behavior, markdown handling, render emission choices, and pass-related flags.

## Important APIs/data structures
- `OutputFormat` supports `Json`, `Html`, and `Doctest`, with `TryFrom<&str>` and `is_json`.
- `InputMode` distinguishes normal inputs from `--merge=finalize` with no input.
- `MergeDoctests` controls doctest merging: `Never`, `Always`, or `Auto`.
- `Options` is the main rustdoc/rustc invocation state: crate identity, sysroot/target, externs, lint data, doctest controls, remap settings, output format, scrape-example options, and build args.
- `RenderOptions` carries renderer-specific state: output path, external HTML, ID map, playground/theme/CSS settings, source generation flags, redirect/map settings, merge/include-parts paths, emitted artifact types, and minification/source expansion flags.
- `EmitType`, `ModuleSorting`, `PathToParts`, and `ShouldMerge` encode specialized CLI values.
- `Options::from_matches` is the main parser.

## Control flow
`from_matches` first handles global early exits such as help, version, and flag categories, then parses rustc-compatible settings: color, JSON/error output, codegen, unstable options, remap paths, diagnostics, crate type, target, sysroot, lints, externs, and search paths. It then validates rustdoc-specific combinations, loads and validates CSS/theme/index/external HTML files, computes markdown and render flags, parses merge and doctest-merge modes, builds `Options` and `RenderOptions`, and returns loaded file paths for dependency tracking. Helper parsers handle stdin/file input, remap-prefix syntax, external HTML root URL maps, include/parts directories, and deprecated/removed option warnings.

## Dependencies
The file depends on `rustc_session::config` for rustc option parsing, `getopts`, `rustc_span` editions/remap scope, `rustc_target::TargetTuple`, rustdoc modules for external HTML, markdown IDs, theme validation, static files, passes, scraping examples, and `core::new_dcx` for diagnostics.

## Integration points
`core::create_config` consumes `Options` plus `RenderOptions` to build a `rustc_interface::Config`. `doctest::run`, `doctest::markdown::test`, and doctest builders consume doctest-related `Options`. HTML rendering consumes `RenderOptions`, `ExternalHtml`, themes, emit settings, merge settings, source-link options, and redirect/source toggles. `markdown_input` routes `.md`/`.markdown` files to standalone markdown processing.

## Risks
This parser is a high-blast-radius compatibility surface. Option interactions can silently change output mode, doctest behavior, or renderer assumptions. File validation has to keep `loaded_paths` complete for dependency tracking. `--merge`, `--merge-doctests`, output-to-stdout, JSON/coverage/check modes, and source-generation flags have many cross-option constraints. Defaults such as doctest merge changing with edition can affect test layout and diagnostics.

## Test/build signals
Build signals include rustdoc CLI tests, UI tests for option diagnostics, theme validation tests, doctest tests, and bootstrap invocations. The parser also compiles against rustc option structs, so rustc-session API changes are immediate build signals.
