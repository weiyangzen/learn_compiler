# Research: sources/rust/src/librustdoc/build.rs

## Purpose
This build script precomputes short SHA-256 suffix files and minified/copy outputs for rustdoc static assets. Doing this at build time avoids hashing and minification work at runtime.

## Important APIs/data structures
`files` is the authoritative list of CSS, JavaScript, license, image, and font assets under `html/static`. The script uses Cargo build-script output `cargo::rerun-if-changed=...`, `OUT_DIR`, `sha2::Sha256`, and `minifier::css` or `minifier::js`.

## Control flow
For each listed asset, the script reads `html/<path>`, emits a rerun directive, computes a SHA-256 digest, formats it as a leading-dash hex suffix truncated to 9 characters, and writes `<OUT_DIR>/<path>.sha256`. It then writes `<OUT_DIR>/<path>.min`: CSS and JS are minified, while all other assets are copied.

## Dependencies
It depends on the `sha2` and `minifier` build dependencies, valid UTF-8 for CSS/JS inputs, the complete static asset list existing in `html/static`, and the Cargo-provided `OUT_DIR`.

## Integration points
rustdoc runtime/static-serving code can include or read the generated hash and minified files from Cargo's output directory. Cargo uses the rerun directives to rebuild generated assets when source static files change.

## Risks
The asset list is manual; adding a new static file without updating `build.rs` means no generated hash/minified copy for that asset. The digest truncation is short and useful for cache busting but not a security boundary. Minifier behavior changes can affect generated assets and tests.

## Test/build signals
Building `librustdoc` should create `.sha256` and `.min` outputs under `OUT_DIR` for every listed file. Missing assets, invalid UTF-8 in JS/CSS, or minifier failures cause build-script panics.
