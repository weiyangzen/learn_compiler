# Research: sources/mold/third-party/blake3/test_vectors/cross_test.sh

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/blake3/test_vectors/cross_test.sh`
Shell workaround for `cross test` not handling path dependencies outside the mounted project root. It clones the whole BLAKE3 repo into a temp dir, rearranges `blake3`, `reference_impl`, and `test_vectors` into one tree, patches `Cargo.toml` paths with `sed`, then runs `cross test "$@"`. Integration role is CI portability for this auxiliary crate. Risks are its brittle repo layout assumptions, dependence on `git`, `realpath`, `mktemp`, and exact `Cargo.toml` strings.
