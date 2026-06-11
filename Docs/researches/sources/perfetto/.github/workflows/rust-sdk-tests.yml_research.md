# Research: sources/perfetto/.github/workflows/rust-sdk-tests.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/rust-sdk-tests.yml`
- Purpose: reusable CI for the Rust SDK, covering format, generated bindings, build, tests, and clippy.
- Key symbols/deps: sets `RUSTUP_HOME`/`CARGO_HOME`, installs rust deps, optionally checks formatting against upstream, regenerates amalgamated C SDK sources, builds `perfetto-sys` with `bindgen`, diffs generated `bindings.rs`, then builds/tests/clippies `contrib/rust-sdk`.
- Integration/risk/study: notable integration point is the pre-generated bindings verification, which prevents drift between checked-in FFI bindings and generated output.
