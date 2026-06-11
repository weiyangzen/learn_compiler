# Research: sources/llvm-project/llvm/unittests/Support/LSP/Transport.cpp

Source group: `group-007259-7177b81ed032`
Grouped report: `Docs/researches/groups/group-007259-7177b81ed032_research.md`

## `sources/llvm-project/llvm/unittests/Support/LSP/Transport.cpp`
- Purpose: exercises `llvm::lsp::JSONTransport` and `MessageHandler` for LSP JSON-RPC send/receive behavior, especially request/response wiring and error paths.
- Important symbols/configuration: `JSONTransport`, `MessageHandler`, `JSONStreamStyle::Delimited`, `transport.reply()`, `messageHandler.method()/notification()/outgoingNotification()/outgoingRequest()`, and `runTransport()` treating EOF as `ECError == std::errc::io_error`.
- Dependencies: `llvm/Support/LSP/{Transport,Logging,Protocol}.h`, filesystem temp-file helpers, `gtest/gmock` matchers like `HasSubstr`.
- Integration role: validates transport-layer contracts used by LLVM LSP servers/clients, including JSON param decoding, unknown-method handling, callback registration for outgoing requests, and duplicate-response suppression.
- Risks: notification parse failures and unknown response handlers are only observable via logging, so those tests intentionally assert little; EOF-as-`io_error` is a subtle contract baked into the helper; duplicate responses are ignored after first handling, which is important for client robustness.
- Study notes: invalid params for typed handlers surface detailed schema-path errors like `missing value at (root).uri`; outgoing request callbacks receive `llvm::json::Value id` plus typed `Expected<T>` decode results.
