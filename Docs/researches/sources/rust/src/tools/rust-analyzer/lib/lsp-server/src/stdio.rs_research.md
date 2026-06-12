# Research: sources/rust/src/tools/rust-analyzer/lib/lsp-server/src/stdio.rs

## Purpose
Creates the standard LSP transport over process stdin/stdout and owns joining the associated IO threads.

## Important APIs/data structures
`stdio_transport` returns outbound `Sender<Message>`, inbound `Receiver<Message>`, and `IoThreads`. `IoThreads` stores reader, writer, and dropper thread handles. `IoThreads::join` propagates IO results and rethrows panics.

## Control flow
The writer thread locks stdout and writes each outbound message, then sends the message to a dropper thread. The reader thread locks stdin, reads framed messages, forwards them over a zero-capacity channel, and exits after forwarding an `exit` notification or EOF. `join` waits reader first, then dropper, then writer.

## Dependencies
Uses `std::io::{stdin, stdout}`, `std::thread`, `crossbeam_channel::bounded`, `log::debug`, and crate-local `Message`.

## Integration points
This is the default transport for LSP server execution. `socket.rs` also uses `make_io_threads` and `IoThreads` for consistent lifecycle management.

## Risks
The writer thread unwraps spawn and channel operation setup; read-side send failures become `io::Error::other`. Joining reader before writer assumes channel closure and exit flow are coordinated by the connection owner. The dropper thread is a workaround for message destruction timing and must continue draining for writer progress.

## Test/build signals
No local tests. Build coverage depends on `crossbeam_channel` and the message framing module; runtime signals are clean process shutdown after LSP `exit` and absence of blocked writer/dropper joins.
