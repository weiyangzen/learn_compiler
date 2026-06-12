# Research: sources/rust/compiler/rustc_llvm/build.rs

## Purpose

`build.rs` configures, compiles, and links rustc's LLVM wrapper library. It queries `llvm-config`, checks available LLVM components, compiles the C++ files under `llvm-wrapper`, emits `cfg(llvm_component = "...")` values, and prints Cargo link directives for LLVM libraries, system libraries, and C++ runtime libraries.

## Important APIs and Data Structures

- `OPTIONAL_COMPONENTS` and `REQUIRED_COMPONENTS` describe LLVM component names rustc can use and must have.
- `detect_llvm_link()` selects static or shared LLVM linking from `LLVM_LINK_SHARED`.
- `restore_library_path()` restores the real dynamic library path observed by bootstrap using `REAL_LIBRARY_PATH_VAR` and `REAL_LIBRARY_PATH`.
- `tracked_env_var_os()` reads environment variables while emitting `cargo:rerun-if-env-changed`.
- `rerun_if_changed_anything_in_dir()` recursively emits `cargo:rerun-if-changed` for wrapper files.
- `execute`, `output`, and `stderr` run commands and enforce successful status.
- `LlvmConfigOutput` and `SplitLlvmConfigOutput` abstract quoted versus unquoted `llvm-config` output, with `shlex` validation on drop.
- `cc::Build` compiles `PassWrapper.cpp`, `RustWrapper.cpp`, `CoverageMappingWrapper.cpp`, `SymbolWrapper.cpp`, and `Linker.cpp`.

## Control Flow

The script returns early when the `check_only` feature or `RUST_CHECK` is active. Otherwise it restores the library path, reads `LLVM_CONFIG`, checks whether `llvm-config --help` supports `--quote-paths`, detects cross compilation from `TARGET != HOST`, and filters `llvm-config --components` to known required/optional components.

After validating required components, it emits rustc `cfg` values, asks `llvm-config --cxxflags` for C++ flags, filters or rewrites target-sensitive flags during cross compilation, defines component macros, applies optional `ENZYME`, `OFFLOAD`, `LLVM_RUSTLLVM`, and `NDEBUG` defines, and compiles the wrapper library.

Linking then queries `llvm-config` for `--libs`, `--system-libs`, and `--ldflags` using static or shared mode. It filters unwanted libraries such as `LLVMLineEditor`, converts full static library paths into Cargo search/link directives, adds target-specific libraries such as `atomic`, `z`, `execinfo`, `shell32`, `uuid`, or `kstat`, parses `LLVM_LINKER_FLAGS`, selects the C++ standard library, and emits additional runtime libraries for platforms such as AIX and MinGW.

## Dependencies

- Depends on Cargo build-script environment variables including `TARGET`, `HOST`, `LLVM_CONFIG`, and optional LLVM/bootstrap variables.
- Uses `cc` for C++ compilation and `shlex` for parsing quoted shell-like flag strings.
- Relies on `llvm-config` behavior and output shape for components, C++ flags, libraries, system libraries, and linker flags.
- Compiles the local `llvm-wrapper` C++ files and includes LLVM headers from the configured LLVM build.

## Integration Points

- Provides `cfg(llvm_component = "...")` values to Rust code so it can conditionally expose LLVM backend features.
- Builds the native `llvm-wrapper` static library that Rust FFI bindings call.
- Emits all Cargo link directives needed for rustc to link LLVM and platform support libraries.
- Coordinates with bootstrap-provided environment variables for reproducible debug info, C++ runtime selection, LLVM assertions, Enzyme, offload, and rustllvm builds.

## Risks

- `llvm-config` output parsing is platform-sensitive; quoted path support is conditional and older LLVM requires whitespace splitting.
- Cross compilation rewrites host triples in include and linker search paths, which can fail if host and target LLVM layouts differ.
- Link library classification is heuristic: full paths, `-l` flags, `.lib`, static archives, and non-LLVM libraries are handled differently.
- Environment variables are part of the build contract; missing `LLVM_CONFIG` or `REAL_LIBRARY_PATH_VAR` causes hard failure.
- The script intentionally suppresses some flags such as `-flto` and selected cross `-m` flags; changes can affect ABI, warning, or link behavior.

## Test and Build Signals

- A full bootstrap or `cargo build -p rustc_llvm` with `LLVM_CONFIG` set should compile the C++ wrappers and link LLVM.
- `RUST_CHECK` and `check_only` should return early without requiring a built LLVM wrapper.
- Build logs should show `cargo:rustc-cfg=llvm_component="..."` for detected components and fail if any required component is absent.
- Cross-target CI and platform-specific bootstrap jobs are the main signals for linker and C++ runtime branches.
