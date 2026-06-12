# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/highlight.rs

## Purpose
This file implements the `highlight` CLI command, which reads Rust code from stdin and writes HTML syntax highlighting to stdout.

## Important APIs/Data Structures
`flags::Highlight::run` is the only entrypoint. It uses `Analysis::from_single_file` to create an analysis context and then calls `highlight_as_html(file_id, self.rainbow)`.

## Control Flow
The command reads all stdin, constructs a single-file analysis rooted at the current directory, asks the IDE layer for highlighted HTML, prints it, and exits.

## Dependencies
It depends on `ide::Analysis`, `ide_db::base_db::AbsPathBuf`, `triomphe::Arc`, and the shared `read_stdin` helper.

## Integration Points
This is a thin CLI wrapper around IDE highlighting. The `--rainbow` flag flows directly into the IDE layer.

## Risks
The command unwraps the highlight result, so IDE highlighting failures panic. It only handles one virtual file from stdin and does not load Cargo context or proc macros.

## Test/Build Signals
There are no local tests. Successful output is an HTML document/string printed to stdout for valid stdin.
