# Research: sources/rustfmt/src/emitter/stdout.rs

## Purpose
`stdout.rs` emits formatted source text to a writer, optionally prefixed with the filename.

## Important APIs/data structures
`StdoutEmitter` stores a `Verbosity`. `StdoutEmitter::new` constructs it. The `Emitter` implementation writes formatted text and returns the default `EmitterResult`.

## Control flow
`emit_formatted_file` writes `"{filename}:\n\n"` unless verbosity is `Quiet`, then writes `formatted_text` exactly as provided. It ignores original text and does not compute diffs.

## Dependencies
The file depends on shared emitter types and `crate::config::Verbosity`.

## Integration points
This backend is selected by `EmitMode::Stdout`. It supports both real files and stdin because it only displays `FileName`.

## Risks
Because it does not compute diffs, `has_diff` is always false/default even when formatted output differs from input. Verbose and normal modes share the same filename header behavior; only quiet suppresses it. The emitter does not append a newline beyond what formatted text already contains.

## Test/build signals
There are no inline tests. CLI stdout tests should verify quiet versus normal headers and exact text preservation.
