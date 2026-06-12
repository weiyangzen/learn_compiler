# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/apple.rs

## Purpose

`apple.rs` contains Apple-target backend helpers for SDK selection, Mach-O platform mapping, undefined-symbol relocation emission, LLVM triple deployment-version insertion, and SDK discovery through Xcode tools.

## Important APIs and Data Structures

- `sdk_name` maps target OS/environment pairs to canonical Apple SDK names.
- `macho_platform` maps target OS/environment pairs to Mach-O platform constants from `object::macho`.
- `add_data_and_relocation` writes architecture-sensitive data and relocations so ld64 treats symbols as undefined.
- `add_version_to_llvm_target` inserts an `OSVersion` into an Apple LLVM target triple.
- `get_sdk_root` queries `xcrun` and emits warnings with helpful notes.
- `xcrun_show_sdk_path`, `xcode_select_developer_dir`, and `stdout_to_path` wrap external tool calls and path conversion.

## Control Flow

SDK and platform helpers are direct target pattern matches with `unreachable!` for invalid Apple combinations. Relocation emission chooses authenticated pointer data for arm64e text symbols, pointer-sized zero data otherwise, aligns the section, appends data, selects Mach-O or generic relocation flags, and adds the relocation.

SDK discovery invokes `xcrun --sdk <sdk> --show-sdk-path`, captures output, filters noisy stderr lines, returns a path on success, or constructs an `XcrunError` on failure. `get_sdk_root` turns failures into warnings, adds notes about why the SDK matters, and augments diagnostics with `xcode-select` information or `DEVELOPER_DIR`/`SDKROOT` guidance.

## Dependencies

The file depends on `object` Mach-O and write APIs, `itertools::Itertools`, `rustc_target` Apple OS/version/target specs, rustc session diagnostics, exported symbol kind, `Command`, `PathBuf`, `OsString`, tracing, and Unix `OsStringExt` when available.

## Integration Points

These helpers are used by Apple linking/object code to pick SDK roots, encode deployment targets into LLVM triples, map object metadata platforms, and synthesize undefined symbol references for exported-symbol handling. The tests module is included under `#[cfg(test)]`.

## Risks

Apple SDK lookup depends on external Xcode tools whose output and caching behavior vary. Cross-compilation shims may report errors on stdout instead of stderr. Mach-O relocation details are architecture-specific; wrong data bytes, alignment, relocation type, or pointer authentication handling can break ld64 behavior. Triple parsing assumes exactly `arch-vendor-os[-environment]` and an unversioned OS component.

## Test and Build Signals

Signals include unit tests for triple version insertion and macOS-only SDK lookup helpers, successful Apple target linking, valid Mach-O platform metadata, correct behavior for arm64e authenticated pointers, and useful warnings when `xcrun` or SDK discovery fails.
