# Research: sources/rust/src/bootstrap/src/core/config/target_selection.rs

## Purpose
This file defines how bootstrap represents build, host, and target selections. It handles user input that may be either a target triple or a path to a custom target JSON file, while keeping the common target value small and `Copy`.

## Important APIs/Data Structures
- `TargetSelection` stores an interned `triple`, optional interned custom target `file`, and a `synthetic` marker.
- `TargetSelectionList` is a wrapper over `Vec<TargetSelection>` so clap can use custom comma-separated parsing.
- `target_selection_list` parses comma-separated selections, ignoring empty entries.
- `TargetSelection::from_user` treats an existing path as a custom target file and derives the triple from its file stem; otherwise it treats input as a raw triple.
- `TargetSelection::create_synthetic` marks generated target specifications.
- `rustc_target_arg` returns the target file path when present, otherwise the triple.
- Predicate helpers include `contains`, `starts_with`, `ends_with`, `is_msvc`, `is_windows`, `is_windows_gnu`, `is_windows_gnullvm`, `is_cygwin`, `needs_crt_begin_end`, and `is_synthetic`.
- `filepath` exposes the custom target file path when present.
- `SplitDebuginfo::default_for_platform` chooses platform defaults for Apple, MSVC, and other targets.

## Control Flow
CLI parsing calls `target_selection_list`, which delegates each item to `TargetSelection::from_user`. Target strings are interned through the global interner to keep copied selections cheap. Later code uses predicate helpers to branch on platform behavior, tool requirements, and default debug info layout.

## Dependencies
The file depends on the config `SplitDebuginfo` type, the global string interner, crate-level `Path` and `env`, and standard formatting traits.

## Integration Points
`flags.rs` uses `target_selection_list` for `--host` and `--target`. `download.rs` uses `TargetSelection` for host-specific executable names and CI availability. `sanity.rs` uses predicates and `filepath` while validating targets and tools. TOML target handling ultimately keys processed target configuration by `TargetSelection`.

## Risks
`from_user` changes meaning depending on whether a path exists at parse time, so relative paths and working directory changes matter. The type is intentionally `Copy`; adding owned non-interned fields would be a broad architectural change. `is_cygwin` depends on `OSTYPE` and Windows substring matching, so platform detection is heuristic.

## Test/Build Signals
Config tests cover target-specific overrides and include custom target maps indirectly. `sanity.rs` provides runtime validation by checking `rustc --print target-list`, custom target files, and `RUST_TARGET_PATH`.
