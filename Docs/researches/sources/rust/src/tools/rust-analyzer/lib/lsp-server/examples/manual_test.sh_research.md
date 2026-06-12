# Research: sources/rust/src/tools/rust-analyzer/lib/lsp-server/examples/manual_test.sh

## Purpose
This shell script manually drives the `minimal_lsp` example by writing a fixed sequence of LSP packets with correct `Content-Length` headers to a FIFO.

## Important APIs/Data Structures
- `PIPE=${1:-/tmp/lsp_pipe}` selects the FIFO path.
- `mkfifo -m 600 "$PIPE" 2>/dev/null || true` creates the pipe if missing.
- `exec 3> "$PIPE"` opens the write end and keeps it open during all sends.
- `send()` computes byte length with `printf '%s' "$body" | wc -c` and writes the LSP header/body pair with CRLF separators.
- The script sends initialize, initialized, didOpen, completion, hover, definition, formatting, shutdown, and exit packets.

## Control Flow
The user starts the example server reading from the FIFO in another terminal, then runs this script. The script opens the FIFO, emits nine JSON-RPC/LSP messages in order, closes the descriptor, and prints a completion message. The sequence matches the documented lifecycle in `minimal_lsp.rs`.

## Dependencies
It depends on Bash, POSIX utilities `mkfifo`, `printf`, and `wc`, a writable FIFO path, and a concurrently running `cargo run --example minimal_lsp` process reading from that FIFO.

## Integration Points
This is a manual validation harness for the `lsp-server` transport parser and the `minimal_lsp` dispatch loop. It exercises initialization, document-open diagnostics, request responses, formatting through rustfmt, and shutdown/exit behavior.

## Risks
- Opening the FIFO for writing blocks until a reader is attached.
- The script ignores an existing FIFO creation error, so a non-FIFO path at the same location could fail later.
- Packet lengths rely on byte counts from the current shell utilities; editing JSON payloads requires preserving exact length calculation.
- Formatting requests require `rustfmt` to be available to the example.

## Test/Build Signals
The signal is successful packet delivery plus observable responses from `minimal_lsp` in the server terminal. It complements `cargo run --example minimal_lsp` and can reveal framing or lifecycle regressions not caught by compilation.
