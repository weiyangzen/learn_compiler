# Research: sources/rust/src/tools/tidy/src/gcc_submodule.rs

## Purpose

`gcc_submodule.rs` ensures the committed `src/gcc` submodule SHA matches the GCC commit required by the GCC codegen backend.

## Important APIs and Data Structures

The public API is `check(root_path, compiler_path, tidy_ctx)`. It reads `compiler/rustc_codegen_gcc/libgccjit.version` and compares it with `git submodule status --cached src/gcc`.

## Control Flow

The check reads and trims the expected GCC SHA, runs Git from the repository root, and returns with an informational message if Git cannot report submodule status. It extracts the first whitespace-delimited field from Git output, strips leading `+` or `-` status markers, and emits an error if the committed submodule SHA differs from the backend's required version.

## Dependencies

Dependencies are `std::fs`, `std::process::Command`, `Path`, and tidy diagnostics. It assumes the Rust-tree locations `src/gcc` and `compiler/rustc_codegen_gcc/libgccjit.version`.

## Integration Points

`main.rs` runs this as a compiler-oriented check with both root and compiler paths. It connects the Git submodule state to codegen backend configuration.

## Risks

The check reads the cached submodule commit, not the working tree checkout, which is correct for committed state but can surprise local developers. Tarballs or Git-less environments skip with a message, so mismatch coverage depends on running inside a Git checkout.

## Test and Build Signals

`x test tidy` reports a mismatch with both actual and required SHAs. A useful manual signal is comparing `git submodule status --cached src/gcc` with the contents of `libgccjit.version`.
