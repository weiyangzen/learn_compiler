# Research: sources/rust/src/bootstrap/src/utils/build_stamp.rs

## Purpose
`build_stamp.rs` manages stamp files that let bootstrap decide whether generated build outputs are current. It also provides stamp constructors for std, rustc, and codegen backend Cargo outputs and a smart hash helper for repository state.

## Important APIs and Data Structures
`BuildStamp` stores a stamp file `path` and in-memory `stamp` content. `BuildStamp::new` creates a default `.stamp` path for a directory, `add_stamp` appends content, `with_prefix` renames the stamp file with a hidden prefix, `write` persists content, `remove` deletes the stamp if present, and `is_up_to_date` compares on-disk bytes to the expected in-memory stamp.

Top-level helpers include `clear_if_dirty`, `codegen_backend_stamp`, `libstd_stamp`, `librustc_stamp`, and `generate_smart_stamp_hash`.

## Control Flow
Stamp use is straightforward: callers construct a stamp for a build output directory, optionally prefix and append data, then write it after producing outputs. Later calls use `is_up_to_date` to compare exact content. `clear_if_dirty` compares the stamp mtime against an input mtime, removes the output directory when dirty, recreates it, and touches the stamp file.

`generate_smart_stamp_hash` runs cached git commands for `diff` and `status --porcelain -z`, allows failures for tarball or non-git cases, then hashes diff output, status output, and caller-provided additional input with SHA-256.

## Dependencies
The module uses `Builder` for verbose logging and command execution context, `TargetSelection`, `Compiler`, `Mode`, `CodegenBackendKind`, `helpers::git`, `helpers::mtime`, `hex_encode`, and the `t!` panic helper. It depends on `sha2` for hashing and standard filesystem APIs.

## Integration Points
Stamp constructors encode bootstrap's Cargo output directory conventions by delegating to `builder.cargo_out`. `read_stamp_file` in `lib.rs` later interprets stamp content for dependency paths. `generate_smart_stamp_hash` integrates with git-aware rebuild decisions while tolerating source tarballs.

## Risks
`with_prefix` panics for prefixes that start or end with `.`, and it assumes the current file name can be UTF-8. `is_up_to_date` panics on read errors other than missing files. `clear_if_dirty` ignores directory removal errors and relies on mtimes, which can be fragile on coarse timestamp filesystems. Smart stamp hashes ignore git command failures by design, so tarball or broken-git cases collapse to hashing only additional input.

## Test and Build Signals
The companion tests cover invalid prefixes, prefix chaining, exact content matching in `is_up_to_date`, and removal. Build signals are stamp file presence/content, verbose `Dirty - <dir>` messages from `clear_if_dirty`, and git command behavior in smart hash generation.
