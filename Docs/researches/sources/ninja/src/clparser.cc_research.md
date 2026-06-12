# Research: sources/ninja/src/clparser.cc

## Purpose

`clparser.cc` implements parsing for Microsoft `cl.exe` output, especially `/showIncludes` lines. It extracts include dependencies, filters system includes, removes the compiler's initial input filename echo, and returns user-facing compiler output.

## Important APIs and Data Structures

- `CLParser::FilterShowIncludes()` extracts dependency paths from lines matching either the default English prefix or a caller-provided prefix.
- `CLParser::IsSystemInclude()` applies a case-insensitive heuristic for Visual Studio and Program Files paths.
- `CLParser::FilterInputFilename()` suppresses likely source filename echo lines ending in C/C++ extensions.
- `CLParser::Parse()` processes full compiler output and fills `includes_` plus `filtered_output`.
- Local helper `EndsWith()` supports extension matching.

## Control Flow

`Parse()` scans the output line by line across CR, LF, and CRLF endings. For include-prefix lines it normalizes the path, filters system includes, and inserts non-system paths into `includes_`. Before any include line has been seen, likely input filename lines are dropped. All other lines are appended to `filtered_output` with normalized newline output.

On Windows, paths are normalized through `IncludesNormalize`. On non-Windows platforms, paths are canonicalized with `CanonicalizePath()`.

## Dependencies

The implementation depends on `clparser.h`, `metrics.h`, `string_piece_util.h`, and either `includes_normalize.h`/`string_piece.h` on Windows or `util.h` elsewhere. It also uses standard string algorithms and assertions.

## Integration Points

This parser feeds Ninja's MSVC dependency discovery path. Its `includes_` set is consumed as discovered header dependencies, and `filtered_output` is what Ninja should show to users after removing `/showIncludes` noise.

## Risks

The system-include filter is heuristic and can drop non-system paths that contain matching substrings. Prefix matching is locale-sensitive unless the caller passes the localized prefix. `FilterInputFilename()` is also heuristic and intentionally only suppresses filename-like lines before include output begins. Platform-specific normalization can produce different deduplication behavior.

## Test and Build Signals

`clparser_test.cc` covers prefix extraction, input filename filtering, system include dropping, duplicate headers, custom prefixes, and path normalization. `clparser_perftest.cc` provides a performance signal for large `/showIncludes` streams.
