# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/rpath.rs

## Purpose
`rpath.rs` computes linker `-rpath` arguments for dynamic library search paths relative to the output artifact. It allows rustc-built binaries and libraries to remain movable as long as their relative layout to dependent libraries is preserved.

## Important APIs/Data Structures
- `RPathConfig<'a>` carries dependency library paths, output filename, Darwin-like target flag, and GNU-linker flag.
- `get_rpath_linker_args()` is the public module entry point used by linking code; it returns linker-native argument pairs.
- `get_rpaths()` computes and deduplicates rpath values.
- `get_rpath_relative_to_output()` builds one `$ORIGIN/...` or `@loader_path/...` path from a library path to the output directory.
- `path_relative_from()` wraps `pathdiff::diff_paths()`.
- `minimize_rpaths()` removes duplicates while preserving first occurrence order.

## Control Flow
`get_rpath_linker_args()` calls `get_rpaths()`, then emits `-rpath <value>` for each minimized rpath. If the linker is GNU-like, it appends `--enable-new-dtags` so DT_RUNPATH is used when available, plus `-z origin` so `$ORIGIN` substitutions are enabled.

For each library, `get_rpath_relative_to_output()` strips the file name from the library and output paths, normalizes empty parents to `.`, canonicalizes both directories, computes a relative path from output directory to library directory, and prefixes it with `@loader_path/` on Darwin or `$ORIGIN/` elsewhere. The result list is deduplicated by `minimize_rpaths()`.

## Dependencies
- `pathdiff::diff_paths` for relative path computation.
- `rustc_fs_util::try_canonicalize` for filesystem normalization.
- `FxHashSet` for order-preserving duplicate filtering when paired with a vector.
- `tracing::debug` for diagnostic logging of inputs and computed rpaths.

## Integration Points
- Called by the linker setup when `-C rpath` or equivalent target behavior requires runtime library search paths.
- Output feeds into `linker.rs`; C compiler drivers may then wrap the args through `-Wl`.
- Darwin behavior aligns with loader `@loader_path`, while ELF/GNU behavior aligns with `$ORIGIN`, RUNPATH, and DF_ORIGIN semantics.

## Risks
- `parent().unwrap()` and `try_canonicalize(...).unwrap()` assume valid paths and existing directories; missing outputs or libraries can panic before linking.
- Canonicalization resolves symlinks, which can change relative paths compared with the user's textual layout.
- `$ORIGIN` is not used on Darwin because Mach-O loaders use different path tokens.
- Deduplication preserves first occurrence but may hide later equivalent paths that differ before canonicalization.

## Test/Build Signals
- Unit tests in `rpath/tests.rs` cover duplicate removal, `$ORIGIN`/`@loader_path` relative paths, and output/library paths without parent directories.
- Link integration tests should confirm produced binaries locate adjacent dynamic libraries after relocation.
- GNU linker command inspection should show both `--enable-new-dtags` and `-z origin` when `linker_is_gnu` is true.
