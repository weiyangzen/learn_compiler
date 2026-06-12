# Research: sources/meson/mesonbuild/scripts/depfixer.py

## Purpose
Rewrites installed binary dependency metadata, especially runtime search paths, for ELF, Mach-O, AIX XCOFF, and JAR files. It removes build-directory rpaths, applies install rpaths, and adjusts platform-specific metadata during install.

## Important APIs/Data Structures
`fix_rpath(...)` is the top-level dispatcher. `Elf` parses ELF headers, sections, `.dynamic`, `.dynsym`, and `.dynstr`; `DynamicEntry`, `DynsymEntry`, `SectionHeader`, and `DataSizes` model binary records. XCOFF support is represented by `Xcoff*Header` classes and `traverse_xcoff()`.

## Control Flow
`fix_rpath` skips file types that cannot have relevant rpaths, handles JAR manifest cleanup, then tries AIX or ELF rewriting. If the file is not ELF, it falls back to Darwin `install_name_tool` when available. ELF rewriting edits DT_RPATH and DT_RUNPATH in place, preserving string-table size constraints.

## Dependencies
Uses `struct`, file permissions, `jar`, `otool`, and `install_name_tool`. Meson dependencies include `OrderedSet`, `generate_list`, and `Popen_safe`.

## Integration Points
Used by Meson's install logic when moving built artifacts from build tree to final install tree. It receives rpath removal sets, install-name mappings, and final install paths from higher-level install code.

## Risks
This code mutates binaries in place and must preserve binary layout. New rpaths cannot exceed old storage. Linker string deduplication requires careful cleaning. Platform tools may be missing or produce unexpected output. AIX archive alignment and ELF endianness/word-size parsing are especially fragile.

## Test/Build Signals
Build/install tests should inspect rpath/runpath before and after installation on supported platforms. Signals include successful install, no unexpected relinks, no corrupted binaries, and graceful no-op behavior for static libraries, headers, DLLs, and non-ELF files.
