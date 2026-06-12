# Research: sources/rust/src/tools/miri/rustfmt.toml

## Purpose

This file defines Miri's rustfmt style. It aligns with rustc formatting defaults where appropriate and adds Miri-specific formatting choices.

## Important APIs/Data Structures

- `style_edition = "2024"` selects the 2024 formatting style.
- `use_small_heuristics = "Max"`, grouped imports, and module import granularity mirror rustc style.
- Miri-specific settings force multiline blocks, avoid extra match-arm blocks, and preserve leading pipes.
- `ignore` excludes `src/bin/log/tracing_chrome.rs` because it is copy-pasted and should remain close to its source.

## Control Flow

There is no runtime control flow. `miri-script` passes this file to rustfmt through `./miri fmt`, and rustfmt applies it to discovered `.rs` files.

## Dependencies

It depends on rustfmt supporting unstable options used by `miri-script` (`--unstable-features`) and recognizing the listed config keys.

## Integration Points

`miri-script/src/commands.rs` locates this file as `rustfmt.toml`, and `util.rs::format_files` runs rustfmt with `--config-path` and `--skip-children`.

## Risks

Changing formatting rules can create large diffs across Miri sources. Removing the tracing_chrome ignore entry can rewrite vendored/copy-pasted code and make future comparisons harder.

## Test/Build Signals

The main signal is `./miri fmt` completing successfully. CI formatting checks should use the same config path to avoid local/CI drift.
