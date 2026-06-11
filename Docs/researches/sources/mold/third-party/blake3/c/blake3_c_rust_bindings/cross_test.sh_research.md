# Research: sources/mold/third-party/blake3/c/blake3_c_rust_bindings/cross_test.sh

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/cross_test.sh`
- Purpose: workaround script for `cross test` path-dependency limitations by cloning/rearranging the project into a temporary self-contained layout.
- Important behavior: clones the repo, moves `blake3_c_rust_bindings`, `reference_impl`, and `c/` into a flatter tree, rewrites the `reference_impl` path in `Cargo.toml`, sets `BLAKE3_C_DIR_OVERRIDE=./c`, writes a minimal `Cross.toml`, then runs `cross test`.
- Dependencies: requires `git`, `realpath`, `mktemp`, `sed`, and `cross`.
- Integration role: only test infrastructure, but directly coupled to the path assumptions embedded in `Cargo.toml` and `build.rs`.
- Risks/study notes: the script is intentionally brittle and layout-dependent; any repo restructuring or Cargo manifest change can silently break this relocation hack.
