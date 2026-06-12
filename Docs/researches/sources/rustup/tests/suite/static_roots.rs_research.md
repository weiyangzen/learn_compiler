# Research: sources/rustup/tests/suite/static_roots.rs

## Purpose
This async generator test captures the root certificates used by selected Rust static-content hosts and regenerates `src/anchors.rs` for use as rustls extra trust roots.

## Important APIs/data structures
`TrackRootVerifier` wraps `WebPkiServerVerifier` and implements `ServerCertVerifier`. It stores the matched `TrustAnchor` in a `Mutex<Option<_>>`. The static `HOSTS` list currently includes Fastly and CloudFront Rust static hosts. `PATH` points to `src/anchors.rs`.

## Control flow
The test builds a `RootCertStore` from `webpki_root_certs::TLS_SERVER_ROOT_CERTS`, connects to each host with `tokio_rustls`, records the verified root anchor, formats the root DER bytes as Rust code, compares with `src/anchors.rs`, and writes then panics if stale.

## Dependencies
It depends on network access, `rustls`, `tokio`, `tokio-rustls`, `webpki`, `webpki-root-certs`, and the AWS-LC rustls crypto provider.

## Integration points
The generated anchors integrate with rustup's TLS/platform verifier configuration. It validates the live certificate chains for rustup's static distribution hosts.

## Risks
This test is live-network and time-sensitive: host certificate chains and root stores can change. It also uses `dangerous().with_custom_certificate_verifier`, so correctness depends on delegating verification to the inner verifier before recording the root.

## Test/build signals
Passing means `src/anchors.rs` matches the current observed roots for the configured hosts. Failure after writing the file signals generated anchor drift.
