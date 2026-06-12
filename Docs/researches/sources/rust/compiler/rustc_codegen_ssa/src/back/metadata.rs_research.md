# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/metadata.rs

## Purpose
`metadata.rs` reads rustc metadata from rlibs and dylibs and creates object-format wrappers that store metadata in link-compatible sections. It handles ELF, Mach-O, COFF, XCOFF/AIX, and WebAssembly differences so metadata is discoverable by rustc while being removed or preserved appropriately by linkers.

## Important APIs/Data Structures
- `DefaultMetadataLoader` implements `rustc_metadata::creader::MetadataLoader`.
- `load_metadata_with()` mmaps an input file and safely produces an `OwnedSlice` from a parser callback.
- `search_for_section()` parses an object file and returns a named section's data, falling back to the whole byte slice if object parsing fails.
- `get_metadata_xcoff()` locates AIX metadata through the `__aix_rust_metadata` symbol in `.info`.
- `create_object_file()` constructs an `object::write::Object` with target endianness, architecture, Mach-O build version, COFF `@feat.00`, ELF OS ABI, ELF flags, and GNU property notes.
- `MetadataPosition` records whether wrapper metadata should be placed first or last.
- `create_wrapper_file()` wraps raw metadata for rlibs using object sections or wasm custom sections.
- `create_compressed_metadata_file()`, `create_compressed_metadata_file_for_xcoff()`, and `create_metadata_file_for_wasm()` build dylib/wasm metadata containers.

## Control Flow
For rlibs, `DefaultMetadataLoader::get_rlib_metadata()` parses the archive, finds `lib.rmeta`, then extracts either `.rmeta` or AIX XCOFF metadata. For dylibs, `get_dylib_metadata()` reads `.rustc` from ordinary shared libraries, while AIX parses the one-member archive and extracts XCOFF metadata through `.info`.

Metadata creation starts by building a target object file when the `object` crate supports the target. `create_wrapper_file()` adds a debug-like section for rlib metadata, marks it removable on COFF/ELF, and uses XCOFF `.info` plus a metadata symbol on AIX. Unsupported non-wasm targets fall back to raw bytes. Wasm targets create a minimal wasm module with a `linking` custom section and the requested metadata custom section.

For dylib metadata, `create_compressed_metadata_file()` prefixes the encoded metadata with `METADATA_HEADER` and the metadata length, writes it into `.rustc`, and adds a dynamic symbol so linkers retain the section. XCOFF uses a special `.data` csect symbol and an `.info` metadata symbol because AIX custom sections are not preserved like ELF/Mach-O/COFF sections.

## Dependencies
- `object` crate read and write APIs for archives, object files, sections, symbols, flags, and target formats.
- `rustc_metadata::EncodedMetadata`, metadata headers, and metadata archive filenames.
- Target and session data from `rustc_session` and `rustc_target`.
- Apple platform helpers from `super::apple`.
- `wasm_encoder` for wasm metadata modules.
- `rustc_data_structures::memmap` and `owned_slice` for safe mmap-backed metadata slices.

## Integration Points
- The crate loader uses `DefaultMetadataLoader` to read metadata from dependency artifacts.
- The archive/link pipeline uses metadata wrapper files when building rlibs and metadata object files when building dylibs.
- `rmeta_link.rs` reuses `search_for_section()` for late link metadata in rlibs.
- `linker.rs` exports the rustc metadata symbol for dylib/proc-macro outputs so metadata remains discoverable after linking.
- Target-specific flags here must match linker expectations and LLVM/object format conventions used by backends.

## Risks
- Metadata section names and flags are format-sensitive; wrong flags can leak metadata into final artifacts or make rustc unable to find dependency metadata.
- XCOFF stores metadata length as `u32` and uses symbol offsets into `.info`; overflow or malformed offsets are fatal parsing risks.
- `create_object_file()` returns `None` for unsupported targets, causing raw metadata fallback unless wasm has a custom path.
- Several write paths use `unwrap()` after object construction or byte writing; invariant violations become compiler panics.
- Mach-O build version, arm64e subtype, ELF e_flags, and COFF safe-SEH features must remain aligned with external toolchain behavior.

## Test/Build Signals
- rlib and dylib dependency loading must successfully find `.rmeta`, `.rustc`, `.info`, or wasm custom metadata sections.
- Cross-target build tests for AIX, COFF, ELF, Mach-O, and wasm exercise the wrapper format branches.
- Linker tests should verify that metadata sections are removed from final artifacts when intended but retained in dylibs where rustc must later load metadata.
- Object inspection tools can validate ELF flags, Mach-O build version load commands, COFF `@feat.00`, XCOFF `.info`, and wasm custom sections.
