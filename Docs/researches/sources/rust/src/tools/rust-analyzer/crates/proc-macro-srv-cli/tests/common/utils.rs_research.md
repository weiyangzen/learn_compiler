# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv-cli/tests/common/utils.rs

## Purpose

Provides shared in-memory IO channels, protocol helpers, token-tree fixtures, and proc-macro-test dylib path lookup for proc-macro-srv-cli integration tests.

## Important APIs and Data Structures

Important types include `ChannelState`, `ChannelWriter`, `ChannelReader`, `JsonLegacy`, `PostcardBidirectional`, and the `TestProtocol` trait. Key functions are `create_channel_pair`, `proc_macro_test_dylib_path`, `create_empty_token_tree`, `with_server`, `request_legacy`, and `request_bidirectional`.

## Control Flow

`with_server` creates paired in-memory byte channels, spawns the server loop in a thread, runs the client-side test closure, drops the writer, and joins the server thread. Protocol helpers serialize one request and read responses, with postcard mode looping through subrequests and writing callback-produced subresponses.

## Dependencies

Depends on std IO/thread synchronization primitives, `paths`, `proc_macro_api` legacy and bidirectional messages, `span`, `tt`, and the `proc_macro_test` fixture crate.

## Integration Points

This file lets both `legacy_json.rs` and `bidirectional_postcard.rs` exercise the real `main_loop::run` logic without relying on OS process spawning or pipes.

## Risks

The custom `BufRead` implementation snapshots available bytes into an internal buffer, so it is suitable for tests but not a production transport. Server thread errors of several IO kinds are tolerated, which avoids shutdown noise but could hide unexpected protocol termination if a test does not assert enough.

## Test and Build Signals

Signals are the integration test suites that import these helpers. If channel framing or protocol read/write semantics change, these helpers are likely to fail before production process tests.
