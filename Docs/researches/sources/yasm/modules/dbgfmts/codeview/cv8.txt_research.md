# Research: sources/yasm/modules/dbgfmts/codeview/cv8.txt

## Purpose
`cv8.txt` is a developer note describing the CodeView 8 debug-section layout Yasm targets for x86 and AMD64 output compatible with MSVC 8-era tooling.

## Important APIs/data structures
This is not C code, but it specifies the binary structures that the CodeView module must emit. It documents `.debug$S` subsections for source filename string tables, source file metadata, section line numbers, and symbol information. It also documents `.debug$T` as type information beginning with a 4-byte version followed by CodeView 5-style type records padded to 4-byte boundaries.

Important record identifiers include `0xF3` for source filename strings, `0xF4` for source file info, `0xF2` for line numbers, and `0xF1` for symbols. Symbol record examples include `0x1101` object filename, `0x1116` creator signature, labels, local/global data, and procedure start records.

## Control flow
The note describes the expected serialization order: `.debug$S` starts with version 4; each major subsection has a 4-byte type and 4-byte length; subsection payloads are 4-byte aligned. Line number subsections describe one code section and may contain one or more source mappings, each followed by offset/line pairs. `.debug$T` starts with version 4 and then emits type records.

## Dependencies
The format depends on CodeView 8 conventions as observed from MASM/MSVC output, plus CodeView 5 symbol/type record conventions. It also depends on object-file relocation concepts such as SECREL and SECTION references.

## Integration points
The file is a reference for `cv-type.c` and other CodeView generator files. The listed `cv8-multi.asm` test specifically validates the note's statement that MASM emits one line-number debug subsection per code section, with source mappings repeated inside it rather than grouping all lines by file.

## Risks
The document is partly empirical: several fields are marked uncertain, including checksum details, statement/breakpoint flags, and creator-record fields. Implementations based on these notes need regression coverage against debuggers and linkers because small ordering or alignment differences can affect WinDbg stepping.

## Test/build signals
This text is not built. Its test signal is conformance: CodeView debug-output tests should preserve the documented ordering, alignment, version fields, and record boundaries.
