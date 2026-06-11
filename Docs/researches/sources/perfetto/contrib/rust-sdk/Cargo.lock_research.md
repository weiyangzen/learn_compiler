# Research: sources/perfetto/contrib/rust-sdk/Cargo.lock

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/Cargo.lock`
Workspace lockfile pinning all Rust crate versions and checksums. It shows the core stack: `perfetto-sdk`, `perfetto-sdk-sys`, proc-macro tooling (`syn`, `quote`, `proc-macro2`), FFI generation (`bindgen`, `cc`), and HTTP/TLS clients (`ureq`, `rustls`) used by examples. Risk surface is mostly dependency drift and native toolchain sensitivity; this file makes builds reproducible.
