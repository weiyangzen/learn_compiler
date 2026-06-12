# Research: sources/rust/library/std/src/sys/path/uefi.rs

## Purpose

This file implements UEFI path syntax and absolute path resolution. It converts shell mappings, device paths, relative-root paths, and relative paths into absolute device-path text usable by UEFI APIs.

## Important APIs/Data Structures

Important constants are `FORWARD_SLASH` and `COLON`. Public items include separator definitions, `is_verbatim_sep`, `parse_prefix`, `HAS_PREFIXES`, `absolute`, and `is_absolute`.

## Control Flow

`absolute` first treats any path containing `:` as a shell-mapped path, resolves the map with `get_device_path_from_map`, and appends remaining components. Paths containing `/` are already absolute device paths. Root-relative paths combine the current volume with remaining components, and relative paths join against `current_dir`, then recurse.

## Dependencies

The file depends on UEFI PAL helpers, `env::current_dir`, `unsupported_err`, `Path` components, `PathBuf`, and byte-level `OsStr` access.

## Integration Points

`sys/path/mod.rs` selects this module for `target_os = "uefi"`. It is used by file and process code that needs UEFI device-path text rather than shell-relative path forms.

## Risks

The algorithm assumes `current_dir` is available and meaningful. It detects absolute shell paths by any colon and device paths by any forward slash, which is simple but can misclassify unusual path text. Recursion must terminate through shell-map or device-path forms.

## Test/Build Signals

Build signals are UEFI target compilation. Tests should cover shell mappings, device paths, root-relative paths, relative paths, missing shell support, `current_dir` fallback, and `is_absolute` classification.
