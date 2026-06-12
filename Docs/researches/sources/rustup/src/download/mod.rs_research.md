# Research: sources/rustup/src/download/mod.rs

## Purpose

This module provides rustup's file download primitive. It supports HTTP(S) downloads through reqwest, local `file:` URLs for tests, optional hashing and progress status updates, resumable partial downloads, timeout/TLS selection through environment variables, proxy detection, and error classification.

## Important APIs and Data Structures

`DownloadOptions` stores TLS backend and timeout and starts a `Download`. `TryFrom<&Process>` reads `RUSTUP_USE_RUSTLS` and `RUSTUP_DOWNLOAD_TIMEOUT`. `Download<'a>` carries URL, destination path, optional `Sha256` hasher, optional `DownloadStatus`, resume flag, and options. `Tls` selects rustls or native-tls behind feature gates. `DownloadError` normalizes HTTP, missing file, message, IO, and reqwest errors.

## Control Flow

`download` wraps `download_impl`, marks status finished/failed, removes failed downloads except resumable network failures, and maps client errors to `DownloadNotExists` versus `DownloadingFile`. `download_impl` opens or resumes the output file, updates hash/status from existing partial contents, chooses a cached reqwest client, runs `execute`, then syncs data. `execute` copies from `file:` URLs or sends HTTP GET requests, adding a Range header when resuming. Resumed HTTP downloads require status 206; normal downloads accept 2xx.

## Dependencies

It depends on `reqwest`, `tokio_stream`, `sha2`, `url`, `env_proxy`, optional rustls/native TLS features, rustup anchors, `DownloadStatus`, `RustupError`, and `Process`.

## Integration Points

Distribution download code and Windows Visual Studio bootstrap installation use this module. Status callbacks feed CLI progress reporting, and hash updates support checksum validation in dist logic.

## Risks

Blocking file IO occurs inside async functions and can stall the runtime. Static reqwest clients ignore later timeout changes after first initialization. Resume safety relies on server range compliance; ignored ranges are treated as errors to avoid corrupt files. Cleanup policy preserves partials only for selected network failures.

## Test/Build Signals

Feature-gated tests cover proxy parsing, SOCKS proxy usage, file-URL resume, deleting partials when a server ignores ranges, and preserving partials after network connect failures.
