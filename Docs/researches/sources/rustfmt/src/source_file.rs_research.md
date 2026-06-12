# Research: sources/rustfmt/src/source_file.rs

## Purpose
This file handles final source-file output concerns: appending terminal newlines and writing formatted files through emitters.

## Important APIs/Data Structures
`append_newline` mutates a formatted string according to style edition. `write_file` loads original text, constructs `emitter::FormattedFile`, and delegates to an `Emitter`. Test-only `write_all_files` emits headers, all files, and footer.

## Control Flow
`append_newline` appends `\n` except for empty files in style edition 2027 and later. `write_file` chooses original text from the filesystem when newline style is explicitly non-auto for real files, otherwise tries `ParseSess::get_original_snippet` before falling back to filesystem reads.

## Dependencies
It depends on filesystem I/O, parse sessions, config file names, emitters, newline style, and style edition. Test-only code depends on config and formatting records.

## Integration Points
Formatting sessions call this when emitting changes/check output. It bridges formatted text with emitter implementations and original file contents needed for diffing or overwrite modes.

## Risks
`write_file` panics if asked to emit a non-real filename to files without parse-session text. Explicit newline-style overrides force filesystem reads because rustc source maps normalize line endings. Edition 2027 changes empty-file output semantics.

## Test/Build Signals
Embedded tests cover newline appending before 2027 and preserving empty files in 2027. Broader signals include emitter modes, stdin output, newline-style conflicts, and filesystem read errors.
