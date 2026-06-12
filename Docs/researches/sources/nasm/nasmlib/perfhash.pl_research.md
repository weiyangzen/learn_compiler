# Research: sources/nasm/nasmlib/perfhash.pl

## Purpose
Generates C headers and sources for case-insensitive perfect-hash-backed string-to-enum tables.

## Important APIs/Data Structures
Parses directives `#name`, `#prefix`, `#guard`, `#special`, `#header`, `#errval`, and `#include`. Uses `%strings`, `%specials`, `%enums`, `%enumvals`, `%stringbyval`, and `gen_perfect_hash` from `phash.ph`.

## Control Flow
The script reads input with include-stack support, strips comments, assigns enum values, validates duplicate names/values and span size, then writes either a header with enum/table declarations and inline helpers or a source file with string table, hash values, and `struct perfect_hash`.

## Dependencies
Requires Perl and NASM's `phash.ph`. Generated C depends on `perfhash.h`, `perfhash_find`, and `invalid_enum_str`.

## Integration Points
Used in NASM build generation for compact keyword or option lookup tables. Header and C modes are invoked separately over the same `.dat` input.

## Risks
Input parsing is strict and lower-case collisions are rejected only in C generation. Include paths are used as written, so generator working directory matters.

## Test/Build Signals
A generated pair should compile, all listed strings should resolve, special enum values should not appear in the string table, and unknown strings should return `errval`.
