# Research: sources/rust/src/tools/compiletest/src/directives/handlers.rs

## Purpose

`handlers.rs` maps directive names to property update functions. It is the main semantic registry for directives that mutate `TestProps`.

## Important APIs and Data Structures

- `DIRECTIVE_HANDLERS_MAP` is a lazily built `HashMap<&str, Handler>`.
- `Handler` wraps a thread-safe function pointer stored in `Arc`.
- `NamedHandler`, `handler()`, and `multi_handler()` provide compact registration helpers.
- `make_directive_handlers_map()` registers handlers for flags, env vars, aux inputs, pass/fail modes, normalization, rustfix, known-bug, FileCheck, minicore, and output behavior.

## Control Flow

`TestProps::load_from()` looks up each applicable `DirectiveLine` by `ln.name` and invokes `Handler::handle()`. Each handler uses `Config` parsing helpers to validate syntax, then mutates one field of `TestProps` or delegates to specialized helpers such as `parse_and_update_aux()`, `parse_edition_range()`, `split_flags()`, or `update_pass_fail_mode()`.

## Dependencies

The file depends on `Config`, `TestMode`, `PassFailMode`, `DirectiveLine`, `TestProps`, auxiliary parsing, edition parsing, normalization structures, `ErrorKind`, `HashMap`, `Arc`, and `LazyLock`.

## Integration Points

`directives.rs` owns `TestProps` and calls this map. `directive_names.rs` must include every handler name for early diagnostics. Runtest modules later consume the populated `TestProps` fields.

## Risks

Handlers rely on panics for invalid directive combinations, such as using pass/fail directives outside UI mode, setting edition through `compile-flags`, enabling incremental through `-Cincremental`, malformed `known-bug`, or unsupported `skip-filecheck` modes. Multi-name handlers must remain synchronized with constants and `PassFailMode::STR_VARIANTS`.

## Test and Build Signals

`directives/tests.rs::handler_names` verifies registration names are known. Other directive tests exercise compile flags, editions, revisions, pass/fail defaults, normalization, known-bug parsing, and FileCheck-sensitive revision restrictions.
