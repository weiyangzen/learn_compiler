# Research: sources/rust/src/tools/rust-analyzer/lib/lsp-server/src/socket.rs

## Purpose
Provides a TCP-stream transport for LSP messages using the same channel-based shape as stdio transport.

## Important APIs/data structures
`socket_transport` returns `(Sender<Message>, Receiver<Message>, IoThreads)`. `make_reader` creates a blocking reader thread over a `BufReader<TcpStream>`. `make_write` creates a blocking writer thread and a drop channel for sent messages.

## Control flow
The input stream is cloned so reader and writer can run independently. The reader loops on `Message::read`, sends each message over a zero-capacity channel, and stops after forwarding an `exit` notification. The writer consumes outbound messages, writes each to the TCP stream, then forwards it to a dropper channel so destruction happens off the writer path.

## Dependencies
Uses `std::net::TcpStream`, `std::thread`, `std::io`, `crossbeam_channel::bounded`, crate-local `Message`, and `stdio::make_io_threads`.

## Integration points
Used by code paths that run rust-analyzer over a socket rather than stdio. It reuses `IoThreads` from `stdio.rs`, so joining behavior is shared between transports.

## Risks
The stream clone and channel sends use `unwrap`, so broken sockets or closed receivers can panic inside threads. Zero-capacity channels provide backpressure but can deadlock if the consumer stops without dropping channels. TCP shutdown semantics are not explicitly handled beyond read EOF and exit notification.

## Test/build signals
No local tests. Confidence comes from the same `Message` framing tests as stdio plus integration tests or manual socket runs that join `IoThreads` cleanly.
