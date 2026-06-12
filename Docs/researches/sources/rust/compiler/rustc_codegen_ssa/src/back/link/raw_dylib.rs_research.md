# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/link/raw_dylib.rs

## Purpose

This file implements raw-dylib support for the linking backend. It groups `#[link(kind = "raw-dylib")]` imports by library, then creates linker-consumable artifacts: Windows COFF import libraries or ELF shared-object stubs.

Raw dylibs let Rust declare external symbols from a dynamic library without requiring a preexisting import library. The file handles symbol collation, duplicate import checks, name decoration, ordinal/data/function metadata, ELF SONAME behavior, and symbol-version stub emission.

## Important APIs and Data Structures

`collate_raw_dylibs_windows` groups Windows raw-dylib imports by DLL filename into ordered import lists. It uses nested `FxIndexMap`s to preserve library and symbol order and reports conflicting calling conventions for duplicate function declarations.

`create_raw_dylib_dll_import_libs` is the Windows artifact generator. It converts grouped `DllImport` entries into `ImportLibraryItem` values and delegates archive/import-library writing to `ArchiveBuilderBuilder::create_dll_import_lib`.

`collate_raw_dylibs_elf` groups ELF raw-dylib imports by target load filename and accumulates a combined `as_needed` flag. It accounts for verbatim names and target DLL prefix/suffix.

`create_raw_dylib_elf_stub_shared_objects` writes temporary `.so` stubs for each grouped ELF raw dylib and returns the generated temporary library filename plus `as_needed`.

`create_elf_raw_dylib_stub` builds the actual ELF shared-object stub bytes using the low-level `object::write::elf::Writer` API. It emits dynamic symbols, dynamic strings, optional GNU symbol version sections, a `DT_SONAME`, and a terminating `DT_NULL`.

## Control Flow

On Windows, callers pass native libraries to `create_raw_dylib_dll_import_libs`. The function filters raw-dylib entries, appends `.dll` unless the library is verbatim, preserves the first import order, checks duplicate calling conventions, and aborts on collected errors. It then chooses a direct or indirect output suffix, decorates i686 names when needed, marks data imports, passes ordinals through, and writes one `.lib` per raw DLL.

On ELF, callers first create an isolated temp directory and add it to the linker search path. `create_raw_dylib_elf_stub_shared_objects` groups raw-dylib imports, uses the declared load filename as the stub SONAME, hashes the load filename and symbols into a collision-resistant temporary library name, writes the stub with `create_new`, and returns that temporary name so the linker can find it via `-l` while recording the real SONAME in `DT_NEEDED`.

`create_elf_raw_dylib_stub` determines target architecture, sub-architecture, endianness, address size, and ELF machine type from the session target. It splits symbol names containing one `@` into base name and version name, reserves sections/tables in the exact order required by the low-level writer, writes headers and empty `.text`/`.data` sections, emits one dynamic symbol per import, optionally emits `.gnu_version` and `.gnu_version_d`, then writes `.dynamic` with `DT_SONAME` and optional `DT_VERDEFNUM`.

## Dependencies

The file depends on `rustc_session::cstore::{DllImport, DllImportSymbolType}` for import metadata, `rustc_hir::attrs::NativeLibKind` for selecting raw-dylib libraries, `rustc_target::spec::Arch` and target object architecture information for platform-specific output, and `rustc_abi::Endian` for ELF byte order.

It uses `rustc_data_structures` maps and stable hashing, `rustc_hashes::Hash128` for deterministic temporary library names, `object::write::elf` for ELF stub construction, and internal helpers from `crate::common`, `crate::back::archive`, `crate::back::metadata`, and `crate::errors`.

## Integration Points

`link.rs` invokes Windows import-library creation when building rlibs and final native links. Direct dependency raw dylibs use `_imports`, while upstream nonstatic dependency symbols use `_imports_indirect`.

`link.rs` invokes ELF stub creation during final native links, adds the temp stub directory to the linker search path, and links returned names verbatim so the temporary filename can differ from the runtime load filename.

`archive.rs` receives `ImportLibraryItem` values and performs the actual COFF import-library generation, either through LLVM/ar archive writer support or MinGW `dlltool`.

Target metadata from the session controls file naming, architecture support, ELF flags, OS ABI, i686 decoration, and whether MinGW naming rules apply.

## Risks

Duplicate Windows imports with the same symbol name but different calling conventions are diagnosed, but comments note unresolved ordinal conflict behavior. Future ordinal support must define how mismatched declarations merge.

i686 decoration depends on `common::i686_decorated_name` and `is_missing_decorations`. Incorrect decoration breaks symbol resolution or imports the wrong decorated function name.

ELF symbol version parsing treats a single `@` as a version delimiter and asserts that the version part does not contain another `@`. Inputs with unexpected version spelling can panic rather than produce a diagnostic.

The low-level ELF writer requires reservation and write order to match exactly. Adding sections or dynamic entries without preserving that order can trigger debug assertions or produce invalid stubs.

ELF stubs use empty `.text` and `.data` sections with synthetic symbol addresses. Linker behavior depends on these being acceptable to GNU ld, LLD, and target-specific linkers.

Temporary stub filenames are deterministic hashes. The hash includes the load filename and symbol names, but not all symbol metadata such as type or size, so changes there may reuse the same name within the same temp directory if only metadata changes.

## Test and Build Signals

Windows validation should cover raw-dylib imports for x86, x86_64, AArch64, Arm64EC-adjacent import-library behavior, data imports, function imports, ordinals, duplicate declarations, MinGW `dlltool`, and non-MinGW import-library generation.

ELF validation should cover generated stubs on 32-bit and 64-bit targets, big- and little-endian targets, symbol versions, static/data/TLS/function imports, verbatim and non-verbatim library names, `as_needed` aggregation, and `DT_NEEDED` using the declared SONAME rather than the temporary filename.

Failure signals include `ErrorCreatingImportLibrary`, raw-dylib unsupported architecture fatals, duplicate declaration diagnostics, and linker failures that cannot resolve symbols from generated import libraries or ELF stubs.
