# Research: sources/rust/compiler/rustc_session/src/config/externs.rs

## Purpose

This module parses the syntactic pieces of individual `--extern` command-line arguments before `config.rs` folds them into the full `Externs` map.

## Important APIs/Data Structures

`ExternOpt` contains `crate_name: String`, `path: Option<PathBuf>`, and `options: Option<String>`. `split_extern_opt` returns this structure or an early fatal diagnostic. Internal helpers `valid_crate_name` and `is_ascii_ident` validate crate names and optional one-level namespaces.

## Control Flow

`split_extern_opt` first separates an optional `=PATH`, then separates optional `OPTIONS:` from the crate name. If `namespaced_crates` is enabled and the apparent crate name starts with an extra colon, it treats the original text as a namespaced crate rather than options. It rejects namespace depth greater than two segments and rejects names that are not ASCII identifiers, optionally suggesting dash-to-underscore replacement.

## Dependencies

The module depends on `PathBuf`, `rustc_errors::{Diag, FatalAbort}`, `EarlyDiagCtxt`, and `UnstableOptions`.

## Integration Points

`config.rs::parse_externs` calls `split_extern_opt`, then interprets the returned options such as `priv`, `noprelude`, `nounused`, and `force`. This split keeps syntax recognition separate from semantic folding and stability checks.

## Risks

Colon parsing is subtle because options and namespaced crates both use colon-like syntax. The function must preserve old `opts:name=path` behavior while accepting `foo::bar` only under `namespaced_crates`. Invalid diagnostics are fatal early errors, so malformed parsing affects CLI UX immediately.

## Test/Build Signals

`config/externs/tests.rs` covers basic forms, invalid repeated-colon cases, nested crate forms under `namespaced_crates`, and too-deep nested crate names.
