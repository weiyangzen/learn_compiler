# Research: sources/rust/compiler/rustc_interface/src/lib.rs

## Purpose
This is the crate root for `rustc_interface`. It declares compiler-internal feature gates, module structure, and the public API re-exports used by compiler drivers.

## Important APIs/Data Structures
The root declares modules `callbacks`, `errors`, `interface`, `limits`, `passes`, `proc_macro_decls`, `queries`, and `util`, plus test module gating. Public re-exports include `setup_callbacks`, `Config`, `run_compiler`, `DEFAULT_QUERY_PROVIDERS`, `create_and_enter_global_ctxt`, `parse`, and `Linker`.

## Control Flow
There is no runtime control flow in the root. It controls module loading and the API namespace available to downstream crates.

## Dependencies
The root itself has no `use` imports beyond re-export paths. Its feature gates enable nightly-only language/library features required by child modules: `decl_macro`, `file_buffered`, `iter_intersperse`, and `try_blocks`.

## Integration Points
Driver crates import the main compiler entry point and configuration through this root. Query and pass helper re-exports let callers avoid depending on private module paths.

## Risks
Changing visibility or re-exports can break compiler drivers. Feature gate changes can break child modules at compile time. Adding modules may affect dependency ordering in the compiler crate graph.

## Test/Build Signals
Primary signals are downstream crate compilation and bootstrap. Behavioral tests exercise the re-exported APIs in `interface`, `passes`, and `queries`.
