# Research: sources/meson/mesonbuild/mformat.py

## purpose

`mformat.py` implements `meson format`, an AST-based formatter for Meson source files. It reads formatter and optional EditorConfig settings, rewrites whitespace/argument layout, optionally recurses through `subdir()` calls, and supports check, diff, inplace, stdout, and output-file modes.

## important APIs/data structures

- `DefaultConfigParser` reads normal config files and headerless defaults.
- `EditorConfig` and `FormatterConfig` dataclasses model supported configuration.
- `match_path(filename, pattern)` implements EditorConfig-style glob matching.
- Visitors `MultilineArgumentDetector`, `MultilineParenthesesDetector`, `TrimWhitespaces`, `ArgumentFormatter`, `ComputeLineLengths`, and `SubdirFetcher` transform or inspect ASTs.
- `Formatter(configuration_file, use_editor_config, fetch_subdirs)` owns config loading and `format(code, source_file)`.
- `add_arguments`, `get_meson_format`, and `run` define the CLI.

## control flow

`run()` validates incompatible options, determines stdin mode, defaults sources to `meson.build`, auto-discovers `meson.format`, and constructs a `Formatter`. For each source it reads code, formats it, optionally queues subdirectories found via `subdir()`, and writes in-place, checks/diffs, writes to `--output`, or prints to stdout. `Formatter.format()` composes default config, editorconfig values, and explicit config, parses code with `mparser`, optionally finds subdirs, annotates condition levels, then runs up to five formatting passes. Each pass trims whitespace/comments/string literals, formats arguments and trailing commas, computes line lengths, and marks arguments/parentheses multiline when needed. `RawPrinter` emits the final source.

## dependencies

The formatter depends on Meson's parser, AST condition-level postprocessor, raw printer, full AST visitor, `MesonException`, `pathname_sort_key`, and `environment.build_filename`. Standard dependencies include `ConfigParser`, `dataclasses`, `difflib`, `re`, `Path`, and `sys`.

## integration points

`mesonmain` registers this command as `format` with alias `fmt`. It consumes `.editorconfig` and `meson.format`, formats Meson language files parsed by `mparser`, and uses `subdir()` calls to recursively discover project build files. The output must remain parse-compatible with Meson's AST printer.

## risks

Formatting mutates AST whitespace nodes directly, so visitor ordering is critical. Recursive formatting trusts literal-string `subdir()` arguments only. EditorConfig matching is hand-implemented and may diverge from the full spec. The formatter only tries five line-splitting passes; pathological inputs may still exceed max length. In-place writes replace files directly rather than via an atomic temp file.

## test/build signals

Tests should cover config parsing and unknown keys, EditorConfig inheritance/root behavior, stdin constraints, check-only and check-diff exit codes, newline modes, recursive subdir queueing, comment preservation, multiline argument/trailing comma decisions, `files()` sorting, string simplification, tab-aware line length, and parse/print idempotence.
