# Research: sources/rust/src/tools/rustfmt/src/emitter/stdout.rs

## Purpose

`emitter/stdout.rs` writes formatted file contents to stdout-style output.

## Important APIs and Data Structures

- `StdoutEmitter` stores a `Verbosity`.
- `StdoutEmitter::new` constructs the emitter.
- The `Emitter` implementation writes the formatted text and optional file header.

## Control Flow

For each formatted file, the emitter writes a `filename:` header followed by a blank line unless verbosity is `Quiet`. It then writes the formatted text exactly as provided. Original text is ignored.

## Dependencies

The module depends on the parent emitter API and `crate::config::Verbosity`.

## Integration Points

This backs `EmitMode::Stdout` and is also appropriate for stdin formatting because it does not require a real path. Consumers choose quiet mode when they need only raw formatted text without a filename banner.

## Risks

Non-quiet mode prepends human-readable headers, which makes the stream unsuitable as direct replacement source text. The emitter does not append a newline after `formatted_text`; it preserves whatever the formatter produced. It always returns the default result even if formatted text differs from original text.

## Test/Build Signals

There are no local tests. Integration signals include stdout mode with real files and stdin, quiet versus normal verbosity, and exact preservation of formatted text bytes after the optional header.
