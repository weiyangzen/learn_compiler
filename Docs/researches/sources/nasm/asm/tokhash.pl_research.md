# Research: sources/nasm/asm/tokhash.pl

## Purpose
Generates NASM keyword/token lookup artifacts from instruction, register, and token data files. It can emit either `tokens.h` or `tokhash.c`.

## Important APIs/data structures
Uses `%tokens` to map lowercase token text to table indices and `@tokendata` to hold generated token records. It imports `phash.ph` for perfect hash generation and verification.

## Control flow
The script reads instruction names from `insnsn.c`, expands register definitions from `regs.dat`, then reads token patterns from `tokens.dat`. For header output it emits `MAX_KEYWORD`. For C output it computes a perfect hash, emits static hash tables, and generates `nasm_token_hash`.

## Dependencies
Requires Perl and `phash.ph`. Input files must match NASM data-file syntax. Generated C depends on `compiler.h`, `nasm.h`, `hashtbl.h`, `insns.h`, and `stdscan.h`.

## Integration points
Generated `nasm_token_hash` is called by `stdscan.c` to classify identifiers as instructions, registers, decorators, prefixes, or ordinary IDs.

## Risks
Duplicate token definitions are fatal. Changes in token data can affect parser behavior, maximum keyword length, and generated hash stability.

## Test/build signals
Build generation should verify no duplicate definitions and successful perfect-hash verification. Scanner tests should confirm new tokens classify correctly and unknown identifiers remain `TOKEN_ID`.
