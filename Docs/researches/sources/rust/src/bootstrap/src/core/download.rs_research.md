# Research: sources/rust/src/bootstrap/src/core/download.rs

## Purpose
This file implements bootstrap download, cache, verification, extraction, and Nix binary-patching helpers for stage0 tools, downloaded CI rustc/LLVM/GCC artifacts, rustfmt, clippy, and beta toolchains.

## Important APIs/Data Structures
- `DownloadSource` distinguishes CI artifacts from dist-server artifacts.
- `DownloadContext` is a lightweight context used for pre-config and config-backed downloads; it carries source paths, host target, cache paths, stage0 metadata, CI status, exec context, and Nix patch settings.
- `Config` helper methods include `create`, `remove`, `tempdir`, `download_clippy`, `download_ci_rustc`, `download_ci_gcc`, `maybe_download_ci_llvm`, `ci_rust_std_contents`, and `ci_rustc_dev_contents`.
- `is_download_ci_available` lists target triples with available downloaded CI rustc artifacts, with a smaller list for LLVM assertions.
- `maybe_download_rustfmt` and `download_beta_toolchain` handle standalone toolchain downloads.
- `verify` computes SHA-256 checksums.
- `unpack` extracts `.tar.xz` archives, filters by component prefix, records some CI component contents, and moves extracted files into the destination root.
- `download_http_with_retries` uses `curl` with retry/timeout options and Windows PowerShell fallback.
- `should_fix_bins_and_dylibs` and `fix_bin_or_dylib` patch ELF interpreters/RPATHs on NixOS or when explicitly configured.

## Control Flow
Download flows first check stamps and existing binaries through `BuildStamp`. Missing or stale artifacts are removed, downloaded into cache directories, optionally verified against stage0 checksums, extracted, patched for Nix when needed, then stamped. CI LLVM downloads additionally detect the relevant LLVM freshness commit, unpack `rust-dev`, adjust `llvm-config` timestamps to force rebuilds, and compare user config against the embedded `builder-config`.

`download_component` builds a cache path, chooses the base URL and verification policy by source, reuses verified cached tarballs when possible, fetches missing tarballs through `download_file`, verifies dist downloads, and calls `unpack`. `download_file` downloads to `out/tmp` first and then atomically moves into cache.

## Dependencies
The file depends on filesystem and I/O APIs, `build_helper` CI/git metadata, `xz2`, `tar`, `sha2`, `semver`, `BuildStamp`, `ExecutionContext`, command helpers, stage0 metadata, `TargetSelection`, `BUILDER_CONFIG_FILENAME`, and final `Config`.

## Integration Points
Config parsing provides host, cache, artifact server, LLVM assertion, and download settings. `toml/llvm.rs` compatibility checking is called after CI LLVM extraction. `config/tests.rs` directly tests `Config::verify`. Build steps rely on downloaded toolchains and extracted content lists for sysroot assembly.

## Risks
Artifact URLs, cache keys, and stamps must stay synchronized with stage0 metadata and CI naming. Incorrect prefix filtering in `unpack` can omit required files or move files wrongly; it relies on `tar` path traversal protection via `unpack_in`. CI artifacts are not checksum-verified, unlike dist artifacts. Nix patching runs external `nix-build` and `patchelf` and may silently skip patching if setup fails.

## Test/Build Signals
`verify_file_integrity` covers SHA-256 verification. Integration signals include successful stage0/beta/rustfmt/clippy downloads, cache reuse, CI rustc/LLVM extraction, builder-config compatibility checks, and passing builds on NixOS with patched binaries.
