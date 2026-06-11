# Research: sources/mold/third-party/blake3/src/io.rs

Source group: `group-007389-6d9fefee0180`
Grouped report: `Docs/researches/groups/group-007389-6d9fefee0180_research.md`

## `sources/mold/third-party/blake3/src/io.rs`
- Purpose: small IO helpers for feeding `Hasher` efficiently from readers or files.
- Important symbols: `copy_wide` reads with a fixed 64 KiB buffer and updates the hasher, retrying on `Interrupted`; `maybe_mmap_file` conditionally memory-maps large regular files when the `mmap` feature is enabled.
- Dependencies: `copy_wide` only needs `std::io::Read` and `crate::Hasher`; `maybe_mmap_file` depends on `std::fs::File` metadata and `memmap2::Mmap`.
- Integration role: backing implementation for `Hasher::update_reader`, `update_mmap`, and `update_mmap_rayon` in `lib.rs`.
- Risks: mmap is intentionally wrapped in a crate-private unsafe abstraction because mapped bytes can mutate underneath readers; correctness degrades to wrong hashes or OS faults rather than Rust memory safety for public callers. The mmap heuristic is coarse: regular file and size >= 16 KiB.
- Study notes: the comments are important here; they document the crate’s memory-model reasoning and why mmap is kept internal rather than exposed as safe borrowed bytes.
