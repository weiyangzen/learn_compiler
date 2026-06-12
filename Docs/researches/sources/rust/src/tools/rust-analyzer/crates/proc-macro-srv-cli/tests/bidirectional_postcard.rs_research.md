# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv-cli/tests/bidirectional_postcard.rs

## Purpose

Integration tests for the CLI main loop in bidirectional postcard mode, using in-memory channels instead of spawned processes.

## Important APIs and Data Structures

The file defines tests for API version checks, macro listing, invalid dylib paths, config changes, panic propagation, basic call flow, and missing macro expansion. It uses `request_bidirectional`, `with_server`, `create_empty_token_tree`, and the `proc-macro-test` dylib fixture.

## Control Flow

Each test starts `main_loop::run` with `ProtocolFormat::BidirectionalPostcardPrototype`, sends a postcard-framed request, handles any subrequests through `reject_subrequests`, then validates the response variant and expected payload. Expansion tests build an empty `FlatTree` at `CURRENT_API_VERSION` and call known macros from the fixture dylib.

## Dependencies

Depends on `expect-test`, `proc_macro_api::bidirectional_protocol`, legacy config/span helper types, and `tests/common/utils.rs`. The whole file is gated behind `sysroot-abi` and rustc-private support when in-tree.

## Integration Points

These tests verify that the postcard transport and bidirectional message loop are behaviorally aligned with the legacy JSON loop for core operations, while also exercising the subrequest-aware receive helper.

## Risks

The tests reject all subrequests, so they do not validate successful rust-analyzer span callback behavior. They also depend on the nightly-only `proc-macro-test` dylib being built by the fixture crate.

## Test and Build Signals

Primary signal is `cargo test -p proc-macro-srv-cli --features sysroot-abi --test bidirectional_postcard`. Expected macro lists are checked with `expect-test`.
