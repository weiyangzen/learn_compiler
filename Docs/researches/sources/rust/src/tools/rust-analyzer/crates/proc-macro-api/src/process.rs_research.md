# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/process.rs

## Purpose

Owns proc-macro server process lifetime, protocol negotiation, synchronized stdin/stdout access, request dispatch, and child-exit error mapping on the client side.

## Important APIs and Data Structures

Important types are `ProcMacroServerProcess`, `Protocol`, `ProcessExit`, `ProcessSrvState`, and the private `Process` wrapper. Key methods include `spawn`, `run`, `find_proc_macros`, `version`, `rust_analyzer_spans`, `expand`, `send_task_legacy`, `run_bidirectional`, `with_locked_io`, and `number_of_active_req`.

## Control Flow

Startup optionally tries bidirectional postcard first when `RUST_ANALYZER_USE_POSTCARD` is set and the rustc version supports `--format`; otherwise it uses the legacy default. Each candidate server is version-checked, rejected if too new, optionally switched to rust-analyzer span mode, then stored with its negotiated protocol. Requests acquire the process IO lock, write one conversation, read the response, and map broken pipes to child-exit diagnostics.

## Dependencies

Depends on std process and IO APIs, `semver`, `stdx::JodChild`, `paths::AbsPath`, `span::Span`, `legacy_protocol`, `bidirectional_protocol`, `ProtocolFormat`, `ProcMacro`, `ProcMacroKind`, and protocol version constants.

## Integration Points

This module is the concrete transport backing `ProcMacroServerPool`. It integrates CLI `--format` selection, protocol version negotiation, legacy JSON helpers, bidirectional subrequest callbacks, and rust-analyzer span mode setup.

## Risks

The protocol is strictly sequential per process because IO is protected by a single mutex. Environment and format negotiation rely on rustc version thresholds and `RUST_ANALYZER_USE_POSTCARD`. Broken-pipe handling only checks child exit when the IO error kind is `BrokenPipe`; other malformed protocol states surface as direct `ServerError`s.

## Test and Build Signals

Exercised indirectly by `ProcMacroClient::spawn`/`with_io_channels` integration tests and by CLI protocol tests. Useful build signals are platform process spawning, Windows PATH patching, and compatibility with both JSON and postcard protocol modules.
