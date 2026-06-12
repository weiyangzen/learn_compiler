# Research: sources/rust/compiler/rustc_driver_impl/src/args.rs

## Purpose

`args.rs` handles early command-line argument acquisition and `@argfile` expansion before full rustc option parsing.

## Important APIs/Data Structures

`Expander` tracks whether shell-style argfiles are enabled, whether the next argument is a `-Z` value, and the expanded output vector. Public functions are `arg_expand_all` and `raw_args`. Internal `Error` variants report UTF-8, IO, and shell parse failures.

## Control Flow

`raw_args` reads `env::args_os`, converting every argument to Unicode or emitting an early fatal diagnostic. `arg_expand_all` feeds each argument to `Expander::arg`. Plain `@file` contents are split by lines; `@shell:path` uses `shlex::split` only after `-Zshell-argfiles` has been observed. The expander conservatively inspects `-Z` forms while preserving all arguments for later parsing.

## Dependencies

The module depends on `std::{env, error, fmt, fs, io}`, `shlex` through the manifest, and `rustc_session::EarlyDiagCtxt` for early errors.

## Integration Points

`rustc_driver_impl::run_compiler` calls these functions before `handle_options`. This makes argfile behavior part of rustc's startup path and must match later unstable-option handling.

## Risks

Argfile expansion happens before normal option validation, so the local `-Z` inspection must remain conservative. Non-Unicode arguments are rejected early. Shell-style parsing can fail and fatal out before session creation.

## Test/Build Signals

Useful tests cover plain argfiles, shell argfiles gated by `-Zshell-argfiles`, separate `-Z shell-argfiles`, invalid UTF-8 files, missing files, malformed shell syntax, and non-Unicode argv handling.
