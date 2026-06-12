# Research: sources/rust/library/std/tests/sync/lib.rs

## Purpose
This is the crate root for the std synchronization integration test suite. It enables unstable sync features, declares submodules, imports shared common helpers, and defines a macro for running tests against poison and nonpoison lock APIs.

## Important APIs/Data Structures
The key helper is `result_unwrap<T, E: Debug>`, which unwraps `Result` values for poison APIs. The `nonpoison_and_poison_unwrap_test!` macro generates two tests from one body: a nonpoison variant using `std::convert::identity` as `maybe_unwrap` and `std::sync::nonpoison as locks`, and a poison variant using `result_unwrap` and `std::sync::poison as locks`.

## Control Flow
At compile time, cfg gates include thread-dependent modules only outside Emscripten/WASI. Macro expansion creates paired test functions with names prefixed by `nonpoison_` and `poison_`.

## Dependencies
The file enables numerous nightly features: const defaults/traits, mapped lock guards, mpmc channels, oneshot channels, once-cell try initialization, lock value accessors, reentrant locks, std internals, and nonpoison sync variants. It references `../common/mod.rs`.

## Integration Points
All listed sync test modules integrate through this root when compiled as the sync test crate. The macro is a central integration point for keeping poison and nonpoison coverage aligned.

## Risks
Macro-generated attributes are limited, as the comment notes most attributes except `cfg` only apply reliably to the first generated test. Feature gates and cfg module selection can hide coverage on unsupported targets.

## Test/Build Signals
Build success confirms all enabled nightly features and modules are coherent. Generated test names and module cfgs determine what the test harness sees.
