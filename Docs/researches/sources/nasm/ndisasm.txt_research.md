# Research: sources/nasm/ndisasm.txt

## Purpose
AsciiDoc manpage source for `ndisasm(1)`, NASM's raw 80x86 binary disassembler.

## Important APIs/Data Structures
Documents CLI options including origin (`-o`), sync points (`-s`), auto-sync (`-a`/`-i`), bitness (`-b`, `-u`), header skip (`-e`), byte skip (`-k`), vendor preference (`-p`), help, and version flags.

## Control Flow
The document describes usage, options, restrictions, and relation to `objdump`. It emphasizes that `ndisasm` treats input as a flat binary stream with no object-file header awareness.

## Dependencies
Depends on AsciiDoc/manpage generation tooling and must track `ndisasm` command-line parser behavior.

## Integration Points
Installed as the user-facing manual for the disassembler and referenced by tooling such as `nxdisasm.pl`.

## Risks
Documentation drift can misstate defaults such as 16-bit mode or vendor names. Auto-sync limitations are important because users may overtrust guessed synchronization.

## Test/Build Signals
Docs should build to a manpage cleanly. CLI smoke tests should verify each documented option is accepted and key restrictions match actual behavior.
