# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/lib.rs

## Purpose

Defines the proc-macro server library API: dylib expander caching, expansion execution, span backend selection, environment/current-directory management, panic/error mapping, and public re-exports used by the CLI.

## Important APIs and Data Structures

Important types include `ProcMacroSrv`, `ProcMacroKind`, `ProcMacroClientError`, `ProcMacroPanicMarker`, `ProcMacroClientInterface`, `ExpandError`, `ProcMacroSrvSpan`, `PanicMessage`, `EnvSnapshot`, and private `EnvChange`. Public re-exports include bridge token types, `SpanId`, `TokenStream`, `TokenStreamIter`, `literal_from_str`, and `literal_to_string`.

## Control Flow

`ProcMacroSrv::expand` loads or reuses an expander, applies temporary environment variables/current directory under a global lock, runs the macro on a scoped thread with an 8 MiB stack, maps bridge panics/cancellations/internal errors, then rolls back environment changes. `list_macros` uses the cached expander, and `expander` reloads when modified time changes.

## Dependencies

Depends on std env/fs/thread/sync APIs, `paths`, `span`, `temp_dir`, local `bridge`, `dylib`, `server_impl`, and `token_stream`. Feature gates require `sysroot-abi` and unstable proc-macro internals.

## Integration Points

This is the direct server API consumed by `proc-macro-srv-cli::main_loop`. It also anchors tests and exports the token/span types needed by protocol conversion code.

## Risks

Environment mutation is process-global and serialized by `ENV_LOCK`; forgetting rollback would leak state across expansions. Expander cache poisoning is recovered, but ABI/dylib reload logic depends on filesystem modified times. Panics not marked as proc-macro panics are resumed, preserving unexpected crash behavior.

## Test and Build Signals

Covered by unit tests under `src/tests`, CLI integration tests, and dylib version tests. Build signals require `sysroot-abi`, rustc proc-macro internals, and fixture dylib availability.
