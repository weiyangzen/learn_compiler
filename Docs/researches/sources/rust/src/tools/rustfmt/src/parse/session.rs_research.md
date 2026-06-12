# Research: sources/rust/src/tools/rustfmt/src/parse/session.rs

## Purpose
This file defines rustfmt's parse session wrapper, including source-map access, ignored-file diagnostic filtering, module path resolution, and snippet lookup.

## Important APIs/data structures
`ParseSess` wraps rustc `ParseSess`, an `IgnorePathSet`, and an atomic reset flag. `SilentOnIgnoredFilesEmitter` suppresses recoverable diagnostics for ignored files while forwarding non-ignorable errors. `default_dcx` builds the diagnostic context.

## Control flow
`ParseSess::new` creates the ignore path set, source map, diagnostic context, and raw parse session. The custom emitter checks diagnostic level and primary span filename; ignored-file diagnostics can set `can_reset`, while fatal or non-ignored diagnostics are emitted and disable reset. Public helpers expose filename, original snippets, source files, line numbers, and module path resolution.

## Dependencies
The file depends on rustc diagnostics, source map, module resolution, `IgnorePathSet`, config color and ignore settings, `SnippetProvider`, and `LineRangeUtils`.

## Integration points
Parser creation, module resolution, formatting visitors, source lookup, file-line filtering, and output emission all depend on this wrapper.

## Risks
Diagnostics filtering is subtle: fatal errors are never suppressible, while recoverable ignored-file errors can be reset. Incorrect span-to-file mapping can hide real errors or reject valid formatting.

## Test/build signals
Embedded tests cover ignored-file diagnostics and reset behavior. Additional signals include parsing ignored files, color/show-parse-errors settings, module path fallback, and line range lookups.
