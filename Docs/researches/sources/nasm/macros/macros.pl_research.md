# Research: sources/nasm/macros/macros.pl

## Purpose
Generates `macros/macros.c` from NASM standard macro source files. It packages `OUT:`, `STD:`, and `USE:` macro blocks into compressed byte blobs and emits lookup code for `%use` packages.

## Important APIs/Data Structures
Key routines are `print_data`, `uleb128`, `addstringlen`, `init_mac`, and `flush_mac`. Macro state is a Perl hash with `name`, `lines`, `ifdefs`, `static`, and `fname`; package lookup uses `gen_perfect_hash` from `phash.ph`.

## Control Flow
The script opens a fixed output file, scans each globbed input, joins backslash continuations, strips comments and whitespace, starts a new macro blob on block markers, and flushes completed blobs. After all input, it builds and verifies a perfect hash and emits `nasm_find_use_package`.

## Dependencies
Requires Perl, `Compress::Zlib`, byte semantics, and NASM's Perl perfect-hash helper `phash.ph`. Generated C depends on `macros.h`, `nasmlib.h`, `hashtbl.h`, and `outform.h`.

## Integration Points
Used by the NASM build to turn macro packages into compiled-in data. The emitted `%use` table integrates with runtime package lookup via CRC64-based perfect hashing.

## Risks
Whitespace normalization is explicitly noted as wrong for strings containing whitespace. Output path is fixed relative to the build tree, and generated symbol names derive from macro/package names.

## Test/Build Signals
A build should regenerate `macros/macros.c` deterministically for unchanged inputs, compile it, and fail if duplicate `USE:` packages or unverifiable hashes are encountered.
