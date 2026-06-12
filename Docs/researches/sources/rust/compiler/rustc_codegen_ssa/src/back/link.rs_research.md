# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/link.rs

## Purpose

This file orchestrates the final linking phase for `rustc_codegen_ssa`. It turns compiled object modules, crate metadata, dependency formats, native-library metadata, target configuration, and codegen options into rlibs, static libraries, dynamic libraries, executables, debug packages, and post-processed artifacts.

The file owns the high-level link flow, linker selection, linker command construction, execution and retry behavior, archive-based rlib/staticlib assembly, native-library ordering, raw-dylib integration, platform-specific linker arguments, split debuginfo packaging, stripping, and linker-output diagnostics.

## Important APIs and Data Structures

`link_binary` is the public entry point. It iterates requested crate types, chooses archive or native linking, emits artifact notifications/profiling data, warns about gold-linked ELF outputs, handles stdout outputs, and removes temporary object files when appropriate.

`each_linked_rlib` walks dependency-format data and calls a callback for every upstream rlib that must be statically linked. It validates missing, incompatible, rmeta-only, and not-found dependency cases.

`link_rlib`, `link_staticlib`, and `link_natively` are the core output builders for rlib, staticlib, and executable/dylib-style outputs.

`LinkerOutput` wraps raw linker stdout/stderr for diagnostics and lints.

`RlibFlavor` distinguishes normal rlib creation from a staticlib base archive that omits rlib metadata and includes allocator objects differently.

`linker_and_flavor` resolves the linker path and `LinkerFlavor` from command-line options, target spec values, inferred linker stems, and `-C linker-features`.

`self_contained_components` decides which rustc-distributed toolchain components to use during linking, including inferred musl and MinGW behavior.

`linker_with_args` is the main command-line constructor. It delegates to many helpers for objects, native libraries, upstream crates, raw dylibs, linker scripts, order-independent options, CRT objects, target-specific settings, and user args.

## Control Flow

`link_binary` first filters crate types that should not be linked under no-codegen/metadata-only conditions. For each linkable output, it creates a temporary directory near the final artifact, computes the output filename, and dispatches by crate type. Rlibs call `link_rlib(...).build(...)`, staticlibs call `link_staticlib`, and other crate types call `link_natively`.

`link_rlib` creates an archive builder, emits metadata and rmeta-link wrapper members, adds local object and dwarf object files, optionally includes allocator objects for staticlib bases, bundles or expands static native libraries, adds Windows raw-dylib import libraries, and appends trailing metadata or bundled libraries in an order chosen to keep archive architecture detection and metadata lookup working.

`link_staticlib` starts from `link_rlib` in `StaticlibBase` mode, then walks linked upstream rlibs. It filters metadata, rmeta-link files, LTO-included Rust objects, and bundled native library members, extracts relevant bundled native libraries to the temp directory, adds those archives, builds the staticlib, and optionally prints required native static libraries.

`link_natively` resolves the linker and self-contained components, builds a `Command` through `linker_with_args`, applies localization and target link environment settings, optionally prints link args, aborts on prior errors, and executes the linker through `exec_linker`. Failed links can be retried after removing unsupported `-no-pie`, `-fuse-ld=lld`, or replacing `-static-pie` with `-static`. Successful links may produce packed debuginfo, run strip tools, or on AIX archive a temporary shared object into the final `.a`.

`exec_linker` first tries normal process spawning unless the command is likely too long. If spawning fails with a command-line-too-big error, or the heuristic predicts it, it writes all arguments into a linker response file and re-invokes the linker with `@file`. MSVC-like response files are UTF-16LE with BOM; others are byte strings with linker-style escaping.

`linker_with_args` constructs arguments in explicit ordering zones. It emits early order-dependent export and pre-link args, CRT objects, linked-symbol synthetic objects, sanitizer runtimes, local objects, metadata, allocator objects, local native libraries, upstream Rust crates, upstream native libraries, raw-dylib stubs/import libraries, late target args, order-independent options, user args, built-in linker scripts, post-link CRT objects, and post-link args.

## Dependencies

The file depends heavily on `rustc_session` configuration, target specs, crate metadata, dependency formats, search paths, diagnostics, lints, temp dirs, and output filename handling. It uses `object` for parsing symbols, sections, and ELF notes, `regex` for linker unsupported-option detection, `thorin` for DWARF package creation, `find_msvc_tools` for MSVC diagnostics, and `itertools` for sorted stable iteration.

Internal dependencies include `archive` for archive builders and import-library creation, `command` for linker invocation storage, `linker` for flavor-specific argument emission, `metadata` for wrapper object creation, `rpath`, `apple`, `rmeta_link`, `raw_dylib`, `versioned_llvm_target`, allocator-shim logic, and codegen result structures.

## Integration Points

`archive.rs` is used to create rlibs/staticlibs, alter upstream rlibs during LTO, extract bundled native libraries, and create raw-dylib import libraries.

`raw_dylib.rs` is invoked from `linker_with_args` for Windows import libraries and ELF stub shared objects. Windows direct raw dylibs are also inserted into rlibs by `link_rlib`.

`super::linker` provides the `Linker` trait implementation that translates generic operations like `link_staticlib_by_path`, `export_symbols`, `gc_sections`, and `set_output_kind` into flavor-specific command arguments.

`rmeta_link` provides the list of Rust object files in an rlib so LTO and staticlib paths can remove only Rust-generated object members while retaining required native members.

Target specs control nearly every branch: linker flavor, archive format, CRT objects, pre/late/post args, self-contained defaults, Apple SDK/deployment args, Windows subsystem, relro, default libraries, raw-dylib support, and platform strip behavior.

## Risks

Argument order is critical. Object and library placement encodes linker symbol-resolution semantics, and moving helper calls across ordering sections can break static archives, `--as-needed`, native library resolution, or exported symbols.

LTO rlib filtering depends on accurate rmeta-link data and `ignored_for_lto`. Incorrect filtering can cause duplicate symbols or missing native objects.

Native-library handling is split between local, upstream Rust crate, upstream dynamic native library, raw-dylib, and staticlib-print paths. Changes can easily alter `#[link]` behavior, as-needed semantics, or duplicate suppression.

The linker retry paths mutate the command destructively with `take_args`. Any new retry must preserve all unrelated args and maintain CRT object replacement order.

Platform-specific code is dense and failure-prone: Apple deployment/SDK arguments, MSVC diagnostics, MinGW self-contained detection, AIX archive output, Solaris strip behavior, Windows response-file encoding, and ELF gold detection all have separate assumptions.

`add_c_staticlib_symbols` rejects C static libraries containing LLVM/LTO objects for cdylib symbol export. That protects correctness but can fail builds when users expect C LTO archives to work.

Temporary cleanup depends on debug-info mode and `save_temps`. Removing objects too early can break dsymutil/thorin or unpacked split debuginfo; preserving too much leaves stale build outputs.

## Test and Build Signals

Primary signals are successful `rustc` builds for rlib, staticlib, dylib, cdylib, proc-macro, sdylib, and executable crate types across GNU, MSVC, Darwin, ELF, AIX, Solaris, Wasm, BPF, PTX, and LLBC-style targets.

Important behavioral tests include LTO and ThinLTO upstream rlib filtering, bundled native static libraries, `#[link(cfg)]`, `#[link(kind = "raw-dylib")]` on Windows and ELF, sanitizer runtimes, split debuginfo packed/unpacked modes, `--print native-static-libs`, `--print link-args`, long command line response-file fallback, unsupported linker flag retry, and linker-output lint filtering.

Diagnostics to watch include `LinkingFailed`, `LinkerNotFound`, archive build failures, missing rlib/rmeta dependency errors, raw-dylib import-library creation errors, native library lookup errors, dsymutil/thorin failures, strip warnings, and the ELF gold deprecation warning.
