# Research: sources/rust/src/librustdoc/error.rs

## Purpose
This file defines rustdoc's path-aware error wrapper and two convenience macros for early-returning path errors from optional or fallible operations.

## Important APIs/data structures
- `Error { file, error }` stores a `PathBuf` plus a stringified error.
- `Display` prints either just the error for empty paths or `"path": error` for path-specific failures.
- `impl PathError for Error` allows `DocFS` and other path-aware code to construct this error type generically.
- `try_none!` converts `None` into a `not found` `Error`.
- `try_err!` converts `Result::Err` into `Error::new`.

## Control flow
The error constructor copies the provided path and stringifies the error. The macros match on their expression and either return the successful value or return immediately with a path-aware error.

## Dependencies
The file depends on standard `error`, `fmt`, and path types plus the local `docfs::PathError` trait.

## Integration points
`DocFS::write` can use `Error` as its synchronous error type. The macros provide shared rustdoc-style error propagation for code that wants file context without repeating formatting logic.

## Risks
`try_err!` refers to `Error::new` and therefore expects the macro expansion scope to have the right `Error` name in scope. Errors are stringified eagerly, so structured underlying error information is lost. Empty path display suppresses file context by design.

## Test/build signals
No local tests are present. Build signals come from macro expansion sites and `PathError` users. Render or file-loading tests can catch user-facing error formatting regressions.
