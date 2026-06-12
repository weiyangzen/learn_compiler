# Research: sources/rustup/src/download/tests.rs

## Purpose

This file tests the download module's proxy handling, resumable download semantics, partial-file cleanup policy, and local HTTP/file test infrastructure.

## Important APIs and Data Structures

Test helpers include `tmp_dir`, `write_file`, `serve_file`, `run_server`, `serve_contents`, and `scrub_env`. The feature-gated nested `reqwest` test module uses `DownloadOptions`, selected `Tls`, `env_proxy::for_url`, reqwest `Client`/`Proxy`, and an atomic call counter for SOCKS proxy detection.

## Control Flow

Proxy tests serialize and scrub proxy-related environment variables before setting test values. `read_basic_proxy_params` validates host/port extraction from `https_proxy`. `socks_proxy_request` starts a TCP listener, configures `all_proxy`, sends a request, and expects a SOCKS connect error plus one listener hit. Resume tests write partial target files and then download either from a `file:` URL or a local hyper server. The hyper server can honor or ignore Range headers; ignored Range responses should cause download failure and target deletion. A network failure test points at an unroutable address and verifies a resumable partial file remains intact.

## Dependencies

It depends on `hyper`, `hyper-util`, `http-body-util`, `tokio`, `tempfile`, `url`, reqwest features, and environment mutation APIs guarded by a static async mutex.

## Integration Points

These tests directly exercise `download::DownloadOptions` and indirectly protect dist downloads and installer bootstrap downloads. The local server simulates enough HTTP behavior to verify Range handling without external network dependency.

## Risks

Environment mutation is process-global and requires strict serialization. The SOCKS test binds a fixed local port, which can conflict if occupied. The network failure test depends on connect behavior for `240.0.0.0:1080`.

## Test/Build Signals

All async tests are feature-gated on reqwest TLS support. Passing tests indicate proxy variables are honored, resume appends correctly, corrupting resume responses delete partials, and client-side network failures preserve resumable partial files.
