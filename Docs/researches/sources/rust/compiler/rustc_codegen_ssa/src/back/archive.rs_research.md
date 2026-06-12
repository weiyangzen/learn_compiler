# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/archive.rs

## Purpose

This file provides the archive-building backend used by `rustc_codegen_ssa` when producing rlibs, static libraries, import libraries, and archive-derived temporary inputs for later link stages. It abstracts archive construction behind `ArchiveBuilderBuilder` and `ArchiveBuilder`, implements the default ar-style builder with `ar_archive_writer`, and includes platform-specific support for Windows import libraries, bundled native libraries inside rlibs, target archive format validation, and macOS fat archive slicing.

The implementation is intentionally deterministic: archive members are written with stable metadata (`mtime`, `uid`, `gid`, permissions), copied from memory-mapped inputs, and emitted through a temporary file before atomic rename.

## Important APIs and Data Structures

`ImportLibraryItem` is the small internal representation of one DLL import-library export entry. It stores `name`, optional `ordinal`, optional decorated `symbol_name`, and `is_data`, then converts to `COFFShortExport` with Arm64EC-specific `import_name` handling.

`ArchiveBuilderBuilder` is the high-level factory and platform hook. Its required method is `new_archive_builder`, while default methods create dynamic-library metadata wrappers, Windows DLL import libraries, and extract bundled native library payloads from rlibs.

`ArchiveBuilder` is the archive writer interface used by linking code. It supports adding a standalone file, adding all selected members from another archive with an optional skip callback, and finalizing to an output path.

`ArArchiveBuilderBuilder` and `ArArchiveBuilder` are the default implementation. `ArArchiveBuilder` keeps `src_archives: Vec<(PathBuf, Mmap)>` so copied members can borrow bytes from mapped source archives until build time, and `entries: Vec<(Vec<u8>, ArchiveEntry)>` to preserve member order.

`ArchiveEntry` differentiates members copied from an existing archive by byte range from standalone filesystem files. Thin archive members are converted to standalone file paths relative to the source archive directory.

Archive format helpers map target archive format strings to `object::read::archive::ArchiveKind`, decide compatibility, and format user-facing warning names.

## Control Flow

DLL import library generation flows through `ArchiveBuilderBuilder::create_dll_import_lib`. MinGW GNU targets write a `.def` file and invoke `dlltool`; other supported Windows targets call `ar_archive_writer::write_import_library` directly with an architecture-derived COFF machine type.

Bundled native library extraction maps the rlib, parses it as an archive, filters members by the requested filename set, extracts the `.bundled_lib` section from selected members, and writes those payloads into the caller's output directory.

`ArArchiveBuilder::add_archive` optionally extracts a matching architecture slice from macOS fat archives, skips duplicate source archives, maps and parses the archive, reads optional rmeta-link metadata for skip decisions, validates the actual archive format against the target format, then appends non-skipped entries in archive order.

`ArArchiveBuilder::build_inner` resolves each queued entry to byte data, creates `NewArchiveMember` records, writes them to a temporary `tmp.a` using the target archive kind, flushes and drops all mapped inputs, then renames the completed file to the requested output. It returns whether any members were emitted.

## Dependencies

The file depends on `ar_archive_writer` for archive and import-library emission, the `object` crate for archive and Mach-O fat parsing, `rustc_data_structures::memmap::Mmap` for memory-mapped inputs, `rustc_fs_util::TempDirBuilder` for atomic temporary output staging, `rustc_metadata::EncodedMetadata` for metadata wrapping, and session/target types from `rustc_session` and `rustc_target`.

Internal dependencies include `super::metadata::{create_compressed_metadata_file, search_for_section}`, `super::rmeta_link`, `crate::common` for MinGW detection, and multiple `crate::errors` diagnostics.

## Integration Points

`link.rs` consumes this file through `ArchiveBuilderBuilder` and `ArchiveBuilder` to produce rlibs and staticlibs, alter upstream rlibs during LTO, add extracted bundled native libraries, and generate raw-dylib import libraries.

`raw_dylib.rs` constructs `ImportLibraryItem` values and delegates Windows import-library emission to `create_dll_import_lib`.

`rmeta_link` integration lets archive consumers identify rust-generated object members without scanning full metadata. This matters for LTO filtering and staticlib construction.

Target configuration feeds directly into archive format selection, supported CPU mapping for import libraries, MinGW tool selection, and Arm64EC import semantics.

## Risks

Archive member order is semantically important. Metadata and rmeta-link members are expected in specific positions by `link.rs`, while `ArArchiveBuilder` only preserves the order in which callers add entries.

The skip callback receives member names and optional rmeta-link metadata. Incorrect rmeta-link parsing or stale member names can cause Rust objects, metadata, or bundled native libraries to be incorrectly retained or removed.

Thin archive handling assumes member names are valid UTF-8 and relative to the archive parent. Non-UTF-8 member names become errors.

MinGW import-library creation treats any `dlltool` stderr as failure because `dlltool` may return success on failure. This is conservative but can reject tools that print benign stderr.

`create_new` is used for import-library outputs and temporary ELF-style stubs, so existing paths fail rather than being overwritten. Callers must provide clean temp paths.

Fat archive extraction only handles Apple macOS targets and AArch64/X86_64 target architectures; other fat archive combinations are ignored.

## Test and Build Signals

Useful build signals include successful rlib/staticlib creation, deterministic archive contents, and absence of `ArchiveBuildFailure`, `UnknownArchiveKind`, `IncompatibleArchiveFormat`, import-library, or bundled-lib extraction diagnostics.

Important platform signals include MinGW raw-dylib/import-library tests, MSVC import library compatibility, Arm64EC import behavior, macOS fat archive inputs, and Windows same-path archive replacement where input mappings must be dropped before rename.

The file has no local unit tests in this subset, so validation likely comes from compiler link tests that exercise rlib creation, staticlib bundling, LTO rlib filtering, `#[link(kind = "raw-dylib")]`, and target-specific archive formats.
