# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/linker.rs

## Purpose
`linker.rs` defines rustc_codegen_ssa's linker abstraction and target-specific command builders. It turns high-level linking intents from `back::link` into concrete command-line arguments for GNU-like linkers, Darwin linkers, MSVC `link.exe`, Emscripten, wasm-ld, AIX, L4Re, NVPTX, LLVM bitcode, and BPF linkers. It also computes the symbol lists that must be exported or forcibly linked for dynamic libraries, executables, LTO, and special target formats.

## Important APIs/Data Structures
- `disable_localization()` forces linker diagnostics into stable English-oriented output via `LC_ALL=C` and `VSLANG=1033`.
- `get_linker()` constructs the appropriate boxed `dyn Linker`, prepares PATH/tool environment, handles MSVC discovery, UWP library paths, `.bat` launch behavior on Windows, and LLD command selection.
- The `Linker` trait is the command-building contract used by the higher-level link pipeline. Its methods cover output kind, static/dynamic library inputs, framework paths, object inputs, section GC, RELRO, optimization, PGO, hardening, debug info, CRT/default library suppression, symbol exports, subsystem selection, and linker-plugin LTO.
- Helper argument adapters `verbatim_args`, `convert_link_args_to_cc_args`, `link_args`, `cc_args`, and `link_or_cc_args` decide whether options are passed directly to a linker or wrapped for a C compiler driver.
- Concrete linker structs include `GccLinker`, `MsvcLinker`, `EmLinker`, `WasmLd`, `L4Bender`, `AixLinker`, `PtxLinker`, `LlbcLinker`, and `BpfLinker`.
- Symbol APIs include `exported_symbols()`, `linked_symbols()`, `exported_symbols_for_non_proc_macro()`, and `exported_symbols_for_proc_macro_crate()`.

## Control Flow
The link layer calls `get_linker()` with a `Session`, linker path, `LinkerFlavor`, self-contained mode, target CPU, and backend name. `get_linker()` creates a `Command`, adjusts environment/tool paths, and dispatches to a concrete `Linker` implementation based on target flavor. Later code drives the trait methods to add output arguments, object paths, libraries, platform hardening flags, debug/strip options, LTO plugin flags, and export files.

For GNU-like linkers, `GccLinker` tracks whether `-Bstatic` or `-Bdynamic` has been hinted, converts dynamic library output into `-shared`/`-dylib`, emits sonames/import libraries, applies RELRO and section GC, and writes platform-specific export lists or version scripts. For MSVC, `MsvcLinker` maps operations to `/DLL`, `/IMPLIB`, `/LIBPATH`, `/OUT`, `/OPT`, `/DEBUG`, `/NATVIS`, `/DEF`, `/SUBSYSTEM`, and guard flags. Other linkers implement narrower command lines suited to their target ABI.

Symbol export flow starts in `exported_symbols()`. Target override lists short-circuit the query-derived path. Proc-macro crates export only the generated proc-macro declarations symbol plus metadata when needed. Other crate types include exported symbols from statically linked dependencies, filter by `SymbolExportLevel`, exclude compiler-builtins from dylib export lists, append allocator shim symbols when required, and add metadata symbols for dylib/proc-macro outputs. `linked_symbols()` builds a related list for symbols that must be referenced by `symbols.o`, but skips staticlib/rlib and full graph LTO cases.

## Dependencies
- Session, target, and codegen configuration from `rustc_session` and `rustc_target`.
- Exported symbol queries and dependency format information from `rustc_middle`.
- Native library lookup from `rustc_metadata`.
- MSVC discovery through `find_msvc_tools`.
- Link command wrapper `super::command::Command`.
- Symbol naming helpers from `back::symbol_export`, allocator-linking decisions from `base`, and diagnostics from `crate::errors`.
- Filesystem writes for temporary export-list, `.def`, version-script, and symbol-list files.

## Integration Points
- Consumed by `back::link` as the target-independent command builder for final linking.
- Relies on `symbol_export.rs` query providers for exported non-generic and generic symbol data.
- Shares target object/link semantics with `metadata.rs`, especially metadata symbols that must remain visible in dylibs.
- Interacts with LTO through `linker_plugin_lto()`, `exported_symbols_for_lto`, `linked_symbols()`, and the decision to skip `symbols.o` references when full LTO may internalize them.
- Uses target options such as `limit_rdylib_exports`, `override_export_symbols`, `dll_tls_export`, `is_like_windows`, `is_like_darwin`, `is_like_wasm`, and linker flavor to choose platform behavior.

## Risks
- Command-line escaping and driver forwarding are fragile: comma-containing linker args must be split to `-Xlinker`, while ordinary args are grouped under `-Wl`.
- Export list generation differs substantially by platform; a missing marker such as `DATA`, a Darwin leading underscore, or a wasm `--export` can change ABI visibility.
- Static/dynamic hint state must be reset between library groups, or later libraries may resolve with the wrong linkage mode.
- Several paths intentionally fatal on unsupported combinations, such as dylib operations on unsupported linkers, BPF staticlibs, WASI reactor on non-wasm linkers, and some LTO/dynamic combinations validated elsewhere.
- Temporary export file creation is a build-critical I/O path; failures are fatal diagnostics.
- The file encodes many target-specific assumptions, so adding or changing a target can regress only one platform's linker command shape.

## Test/Build Signals
- Unit coverage in `linker/tests.rs` verifies `convert_link_args_to_cc_args()` for rpath-style arguments and comma-containing arguments.
- Build coverage comes from rustc target test suites that exercise each linker flavor and crate type.
- Runtime/link signals include successful generation of dylibs/cdylibs/proc macros, correct exported symbol sets under `nm`/`dumpbin`/`wasm-objdump`, and absence of unwanted symbols when `limit_rdylib_exports` applies.
- LTO builds should verify that linker-plugin arguments and symbol export preservation work with GNU, wasm-ld, and backend-specific plugins.
