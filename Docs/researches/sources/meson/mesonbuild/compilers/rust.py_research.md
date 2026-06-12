# Research: sources/meson/mesonbuild/compilers/rust.py

## Purpose
This file implements Meson's Rust compiler support for `rustc`, `clippy-driver`, and `rustdoc --test`. It maps Meson compiler/linker abstractions onto rustc's `-C`, crate, edition, sysroot, native library, LTO, coverage, sanitizer-link, and Windows CRT behavior.

## Important APIs and Data Structures
Important top-level helpers are `_TargetParser`/`parse_target`, `get_rustup_run_and_args()`, and `rustc_link_args()`. `RustSystemDependency` marks Rust-specific compile-argument dependencies. `RustCompiler` is the primary implementation and defines warning-level behavior, `MSVCRT_ARGS`, Rust options (`std`, `dynamic_std`, `nightly`), sysroot/target/cfg caches, native static library discovery, and many linker-argument wrappers. `ClippyRustCompiler` changes only `id`, while `RustdocTestCompiler` delegates sysroot/cfg queries back to the underlying rustc and suppresses output/dep/debug flags.

## Control Flow
Initialization records rustup invocation structure, registers base options, detects beta/nightly state from `full_version`, and records whether `--check-cfg` is available. `init_from_options()` validates the `nightly` option. Sanity checking compiles either a normal `main` or a bare-metal `#![no_std]` entry point, then queries `--print native-static-libs`. Many Meson linker hooks call the superclass and wrap the resulting linker flags as repeated `-C link-arg=...` pairs. Target triple detection first parses explicit `--target`, then falls back to `rustc -vV`.

## Dependencies
The module uses `argparse`, `functools.lru_cache`, regexes, `Popen_safe`/`Popen_safe_logged`, Meson exceptions, version comparison, `InternalDependency`, `VisualStudioLikeLinkerMixin`, `OptionKey`, compiler base classes, and `is_library()`.

## Integration Points
Build targets call into this compiler for crate type, edition, LTO, coverage, profile, rpath, and link-argument generation. Windows builds integrate with Visual Studio-like linkers through `b_vscrt`. Rustup integration lets Meson locate sibling tools such as `rustdoc` while preserving the selected toolchain. `RustSystemDependency` allows explicit Rust compile args even though normal external dependencies contribute only link metadata.

## Risks
`full_version` is treated as containing beta/nightly markers, so callers must provide it. Native static library parsing depends on rustc stderr containing `native-static-libs:` except for accepted bare-metal and Emscripten cases. Many features depend on rustc version gates, nightly allowance, or linker identity, and incorrect wrapping of linker args can silently change link behavior. `lib_file_to_l_arg()` deliberately rejects many filename forms.

## Test and Build Signals
Signals include sanity compilation, successful `--print sysroot`, `--print target-libdir`, `--print cfg`, `--print native-static-libs`, correct `--edition=...` emission, and wrapped linker flags. Tests should cover rustup command splitting, explicit `--target` parsing, Windows CRT link args, Thin/default LTO behavior by crate type, `rustdoc` creation, and optional nightly-only `--env-set` support.
