# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/transport/postcard.rs

## Purpose

Implements COBS-framed postcard serialization for the bidirectional proc-macro protocol prototype.

## Important APIs and Data Structures

Important functions are `read`, `write`, `encode`, and `decode`. The buffer type is `Vec<u8>`, and messages are encoded/decoded with `postcard::to_allocvec_cobs` and `postcard::from_bytes_cobs`.

## Control Flow

`read` clears the buffer and reads until the COBS zero delimiter, returning `None` at EOF. `write` sends the encoded bytes and flushes. Encoding and decoding map postcard errors into `io::ErrorKind::InvalidData`.

## Dependencies

Depends on `std::io`, serde traits, and the `postcard` crate. It is consumed by bidirectional protocol message implementations.

## Integration Points

This transport is used when the client and CLI agree on `ProtocolFormat::BidirectionalPostcardPrototype`, enabling compact binary messages and subrequest/subresponse conversations.

## Risks

COBS framing requires every encoded message to include the delimiter expected by postcard. Any mismatch between enum variant order or struct layout across client/server will decode as invalid data or, worse, a valid but wrong message.

## Test and Build Signals

Covered by `bidirectional_postcard.rs` integration tests for version checks, macro listing, config, expansion errors, and basic call flow.
