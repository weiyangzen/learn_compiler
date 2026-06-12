# Research: sources/rust/compiler/rustc_span/src/profiling.rs

## Purpose
`profiling.rs` adds a small extension trait for recording self-profiling event arguments that include both a caller-provided label and a rendered `Span`. It bridges profiling event recording with source-map span formatting.

## Important APIs/Data Structures
- `SpannedEventArgRecorder` is an extension trait with `record_arg_with_span`.
- The implementation targets `rustc_data_structures::profiling::EventArgRecorder<'_>`.
- `record_arg_with_span(source_map, event_arg, span)` records the provided event argument and then records `source_map.span_to_string(span, RemapPathScopeComponents::DEBUGINFO)`.

## Control Flow
Callers with an active profiling event argument recorder invoke `record_arg_with_span`. The method first records the supplied argument, then formats the span through `SourceMap` using the debuginfo path-remapping scope and records that formatted location as a second argument.

## Dependencies
- `EventArgRecorder` is provided by `rustc_data_structures::profiling`.
- `SourceMap` supplies `span_to_string`.
- `crate::Span` is the source span being recorded.
- `RemapPathScopeComponents::DEBUGINFO` determines path-remapping behavior for the formatted span.
- The generic event argument must implement `Borrow<str> + Into<String>`, matching `record_arg` expectations.

## Integration Points
- Self-profiling users can add span context to generic activities without each call site duplicating source-map formatting logic.
- The method intentionally records at least one regular event argument before the span argument, matching profiling requirements for costly event arguments.
- Path rendering follows debuginfo remapping policy, making the output suitable for profiler artifacts rather than diagnostics.

## Risks
- Span formatting can be relatively expensive and depends on a valid `SourceMap`.
- Using the debuginfo scope rather than diagnostics scope is intentional; changing it can alter path privacy/reproducibility characteristics in profiling output.
- Profiling code requires at least one event argument when costly arguments are enabled; removing the first `record_arg` would risk runtime panics.

## Test/Build Signals
- Build coverage ensures the extension trait matches `EventArgRecorder`'s API.
- Self-profiler integration tests or manual profiling runs should show two event arguments when this helper is used.
- Path-remapping tests for debuginfo indirectly validate the span string recorded here.
