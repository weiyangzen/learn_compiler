# Research: sources/rust/src/librustdoc/lib.rs

## Purpose

This file is rustdoc's crate root and command-line entrypoint. It declares compiler feature gates and rustc-private dependencies, registers rustdoc modules, initializes logging/diagnostics, parses CLI options, chooses input mode, runs rustc analysis, and dispatches to doctest, markdown, HTML, or JSON output.

## Important APIs and Data Structures

- `main() -> ExitCode` installs the ICE hook, initializes rustdoc logging, gathers raw args, and runs `main_args` inside rustc's exit-code wrapper.
- `init_logging` configures a tracing subscriber from `RUSTDOC_LOG` and `RUSTDOC_LOG_COLOR`.
- `opts()` defines rustdoc CLI option groups.
- `usage`, `wrap_return`, `run_renderer`, `run_merge_finalize`, `main_args`, and `dump_feature_usage_metrics` handle the major operational modes.
- Module declarations expose internal subsystems such as `clean`, `config`, `core`, `formats`, `html`, `json`, `lint`, `markdown`, and `passes`.

## Control Flow

`main_args` strips the binary name, expands `@argfile` arguments, parses CLI matches, converts them into rustdoc options, creates diagnostics, and handles input modes. Markdown and doctest inputs return early through specialized paths. Rust source input goes through `interface::run_compiler`, parses the crate, enters global context, runs rustdoc core cleaning/passes, optionally scrapes examples, emits delayed lints and dep-info, and finally dispatches to HTML or JSON renderers unless coverage or check mode exits early.

## Dependencies

This file is deeply integrated with rustc crates including `rustc_driver`, `rustc_interface`, `rustc_session`, `rustc_middle`, `rustc_span`, and `rustc_errors`. It depends on local rustdoc modules for configuration, diagnostics, caches, rendering, markdown, doctests, examples, and metrics.

## Integration Points

- `config::Options::from_matches` determines the mode and render options.
- `core::run_global_ctxt` produces the cleaned crate, render options, cache, and expanded macro data consumed by renderers.
- `formats::run_format` is called through `run_renderer` for HTML and JSON.
- `markdown::render_and_write` handles standalone markdown HTML generation.
- `doctest` paths bypass normal documentation rendering.

## Risks

This file coordinates many modes with early returns, so option interactions are easy to regress. Logging initialization must account for multiple tracing crates under different build modes. Markdown rendering creates a phony crate to reuse compiler infrastructure. Renderer errors are converted into fatal diagnostics, so error context must remain useful.

## Test and Build Signals

Rustdoc CLI, doctest, markdown, JSON, HTML, merge-finalize, dep-info, and coverage tests exercise this entrypoint. Build failures catch option and rustc API drift. Manual runs with `RUSTDOC_LOG` can validate logging setup and renderer dispatch.
