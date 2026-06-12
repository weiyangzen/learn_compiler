# Research: sources/rust/library/std/src/sys/args/wali.rs

## Purpose
Implements argument retrieval for wasm-linux/WALI environments via imported WALI functions.

## Important APIs/Data Structures
Re-exports common `Args`, defines unsafe `init(argc, argv)`, public `args()`, and internal WALI imports `__cl_get_argc`, `__cl_get_argv_len`, and `__cl_copy_argv`.

## Control Flow
Initialization ignores the raw argc/argv parameters and populates a `OnceLock<Vec<OsString>>` from the WALI API. Each argument length is queried, a buffer is allocated, WALI copies the bytes, and the result is converted with Unix `OsStringExt`. `args` clones the cached vector or returns empty if not initialized.

## Dependencies
Depends on WALI imports, `CString`, Unix `OsStringExt`, `OnceLock`, and common `Args`.

## Integration Points
Selected by `args/mod.rs` for `all(target_family = "wasm", target_os = "linux")`.

## Risks
FFI buffer handling depends on WALI writing valid C-string-compatible data into the allocated buffer. Missing `init` yields empty args.

## Test/Build Signals
Build signal is the wasm import module `wali`. Runtime tests need a WALI host to verify argc/argv copy behavior.
