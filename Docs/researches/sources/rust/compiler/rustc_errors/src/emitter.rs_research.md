# Research: sources/rust/compiler/rustc_errors/src/emitter.rs

## Purpose
This file defines the common `Emitter` trait and shared helpers used by all diagnostic output backends. It covers output capabilities, inline suggestion formatting, macro span repair/backtrace labels, color configuration, destination creation, whitespace normalization, and suggestion-confusion detection.

## Important APIs and data structures
`Emitter` is the backend trait for structured diagnostics plus optional artifact, timing, future-breakage, and unused-extern notifications. `HumanReadableErrorType` configures rendered diagnostic style inside JSON. `TimingEvent` labels timing starts and ends. `EmitterWithNote` wraps another emitter and appends a note to every diagnostic; `SilentEmitter` drops diagnostics. `ColorConfig` maps compiler color policy to `anstream::ColorChoice`, and `OutputTheme` selects ASCII or Unicode decoration. `Destination` is an `AutoStream<Box<dyn Write + Send>>`. `ConfusionType` classifies visually subtle suggestions involving case or digit/letter differences.

## Control flow
Backends call the default `primary_span_formatted` before rendering; it converts exactly one simple, short, single-part suggestion into a primary span label and clears the suggestion list. `fix_multispans_in_extern_macros_and_render_macro_backtrace` first records macro-span context, optionally rewrites spans from external macro definitions to call sites, adds macro backtrace labels, and adds a note suggesting `-Z macro-backtrace` when relevant. `stderr_destination` resolves color choice early, wraps stderr in a buffering writer on non-Windows, and relies on flush for atomic-ish output. `normalize_whitespace` scans characters through a sorted replacement table. `detect_confusion_type` compares source snippets against suggestions and labels likely visual confusions.

## Dependencies
This file depends on `anstream`/`anstyle` for terminal output, `rustc_span` for source maps and macro expansion data, `rustc_error_messages` for formatting arguments, and crate diagnostic structures such as `DiagInner`, `MultiSpan`, `Subdiag`, `CodeSuggestion`, `SuggestionStyle`, `Level`, and `Style`.

## Integration points
`AnnotateSnippetEmitter` and `JsonEmitter` both implement this trait and use its default macro/suggestion helpers. `DiagCtxtInner` stores a boxed `DynEmitter` and calls these methods for all output. Session configuration controls `ColorConfig`, macro-backtrace behavior, source-map availability, and JSON timing support.

## Risks
Macro span rewriting is heuristic and can move diagnostics from external macro definitions to call sites, which improves readability but may hide detail. Inline suggestion promotion gives special importance to one suggestion and therefore intentionally avoids multi-suggestion cases. `Buffy::drop` panics on unflushed buffered output, so emitter paths must flush consistently. Unicode replacement and width handling must stay aligned with `rustc_span::char_width` or underlines can drift.

## Test/build signals
There are no local tests in this file. The strongest signals are UI tests for diagnostic rendering, macro-backtrace tests, color/terminal snapshots, and JSON rendered-output paths. Compile-time signal covers `anstyle`, `anstream`, and `rustc_span` API compatibility.
